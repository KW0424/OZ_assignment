# 🐳 Docker로 FastAPI + LLM 서빙 환경 만들기

> 📅 학습 기간: 2026.12.10 ~ 2026.12.14 (Docker 1~3일차)
> 🧑‍💻 작성자: 이규원 · 오즈코딩스쿨 AI 헬스케어 8기
>
> **세 줄 요약**
> 1. Docker는 "내 컴퓨터에선 되는데?" 문제를 없애려고 **실행 환경까지 통째로 포장**하는 도구다.
> 2. Docker Compose는 api · db · redis · worker처럼 **여러 컨테이너를 YAML 하나로** 같이 띄우고 관리한다.
> 3. LLM은 동시 요청에 약하므로, **요청 접수(FastAPI)와 추론(Worker)을 나누고 Redis로 연결**한다.

---

## 목차
1. [Docker 기본 개념](#1-docker-기본-개념)
2. [Dockerfile 작성과 빌드](#2-dockerfile-작성과-빌드)
3. [Docker Compose](#3-docker-compose)
4. [컨테이너끼리 통신하기](#4-컨테이너끼리-통신하기)
5. [Volume과 Bind Mount](#5-volume과-bind-mount)
6. [LLM을 API에서 바로 부르면 생기는 문제](#6-llm을-api에서-바로-부르면-생기는-문제)
7. [Redis 실습 (Key-Value · Queue · Pub/Sub)](#7-redis-실습)
8. [API / Worker 분리 구조](#8-api--worker-분리-구조)
9. [코드 진행 상황](#9-코드-진행-상황)
10. [트러블슈팅 기록](#10-트러블슈팅-기록)
11. [스스로 점검](#11-스스로-점검)

---

## 1. Docker 기본 개념

개발 PC와 서버는 OS, Python 버전, 설치된 라이브러리가 서로 다르다. 그래서 같은 코드도 어디서 돌리느냐에 따라 결과가 달라진다. Docker는 **코드 + 실행 환경**을 한 덩어리로 묶어서 어디서든 똑같이 실행되게 해준다.

| 용어 | 한 줄 설명 | 비유 |
|---|---|---|
| Dockerfile | 이미지를 만드는 순서를 적은 파일 | 레시피 |
| Image | OS·라이브러리·코드가 담긴 읽기 전용 틀 | 밀키트 |
| Container | 이미지를 실제로 실행한 프로세스 | 조리해서 나온 요리 |

```
Dockerfile ──(docker build)──▶ Image ──(docker run)──▶ Container
```

- 이미지 하나로 컨테이너를 여러 개 만들 수 있다.
- 컨테이너는 서로 격리돼 있지만 가상머신과 달리 호스트 커널을 공유해서 가볍다. (맥에서는 Docker Desktop이 띄운 리눅스 위에서 돈다.)
- **종료 ≠ 삭제.** `docker stop`은 멈추기만 하고, `docker rm`(또는 `compose down`)을 해야 지워진다.

### 자주 쓴 명령어

| 명령어 | 하는 일 |
|---|---|
| `docker images` | 내려받은/만든 이미지 목록 |
| `docker run -it python:3.10-slim bash` | 새 컨테이너 만들고 안으로 들어가기 |
| `docker ps` / `docker ps -a` | 실행 중인 / 종료된 것까지 전부 보기 |
| `docker start <ID>` | 멈춘 컨테이너 다시 켜기 (`run`은 매번 **새로** 만든다) |
| `docker stop <ID>` | 컨테이너 멈추기 |
| `docker exec -it <이름> bash` | 켜져 있는 컨테이너 안에서 셸 열기 |

> 💡 `-i`는 키보드 입력 연결, `-t`는 터미널 화면 할당. 둘 중 하나라도 빠지면 입력이 안 되거나 화면이 이상하다.

---

## 2. Dockerfile 작성과 빌드

```dockerfile
FROM python:3.14-slim          # ① 베이스 이미지
WORKDIR /app                   # ② 컨테이너 안 작업 폴더
COPY main.py main.py           # ③ 내 파일 → 이미지 안으로 복사
RUN pip install "fastapi[standard]" sqlalchemy pymysql cryptography redis   # ④ 빌드할 때 실행
CMD ["fastapi", "run", "--reload"]   # ⑤ 컨테이너가 켜질 때 실행
```

| 명령 | 실행 시점 | 포인트 |
|---|---|---|
| `FROM` | 빌드 시작 | `python:3.14` 처럼 콜론 뒤 **공백 금지** |
| `WORKDIR` | 빌드 | 없으면 자동 생성 |
| `COPY` | 빌드 | Build Context(빌드 기준 폴더) 안 파일만 복사 가능 |
| `RUN` | **빌드할 때 한 번** | 패키지 설치 |
| `CMD` | **컨테이너 시작할 때마다** | 기본 실행 명령 |

```bash
docker build -t myapp .          # . = 현재 폴더를 Build Context로
docker run -p 9000:8000 myapp    # 내 PC 9000 → 컨테이너 8000
```

- 접속: `http://127.0.0.1:9000/docs`
- `fastapi run`은 기본으로 `0.0.0.0`에 바인딩된다. 컨테이너 안 서버가 `127.0.0.1`에만 열려 있으면 바깥(내 PC)에서 접근이 안 된다.
- **내 PC에 fastapi가 깔려 있어도 컨테이너엔 없다.** 환경이 완전히 따로라서 Dockerfile에서 다시 설치해야 한다.

---

## 3. Docker Compose

컨테이너가 2개, 3개, 4개로 늘어나면 `docker run`을 하나씩 치기 힘들다. Compose는 **전체 서비스 구성을 `docker-compose.yml` 한 파일로 선언**하고 명령 한 줄로 같이 올리고 내린다.

```bash
docker compose up -d            # 전부 백그라운드 실행
docker compose up -d --build    # Dockerfile/패키지 바꿨을 때 다시 빌드
docker compose ps -a            # 상태 확인 (꺼진 것 포함)
docker compose logs -f worker   # 특정 서비스 로그 실시간
docker compose exec redis redis-cli   # 서비스 이름으로 접속
docker compose config           # YAML 문법/들여쓰기 검증
docker compose down             # 컨테이너 + 네트워크 삭제
```

| docker | docker compose | 차이 |
|---|---|---|
| `docker exec -it 08_docker-redis-1 ...` | `docker compose exec redis ...` | compose는 **서비스 이름**으로 부름 |
| `docker logs <컨테이너>` | `docker compose logs <서비스>` | |
| `docker build` / `docker run` | `docker compose build` / `up` | |

> 💡 컨테이너 이름은 `폴더명-서비스명-번호` 규칙으로 붙는다. 강사님 폴더(`docker`)와 내 폴더(`08_docker`) 이름이 달라서 `docker-redis-1`이 없다는 에러가 났다. **compose 명령으로 서비스 이름을 쓰면 폴더 이름과 상관없다.**

### YAML 규칙
- 들여쓰기로 부모/자식을 구분한다. **탭 금지, 스페이스만.**
- `key: value` 에서 콜론은 하나, 뒤에 한 칸 띄우기. (`MYSQL_DATABASE:: fastapi` ❌)
- `build`는 Dockerfile로 직접 빌드, `image`는 만들어진 이미지 가져다 쓰기.

---

## 4. 컨테이너끼리 통신하기

같은 compose 파일 안 서비스들은 자동으로 같은 네트워크에 묶이고, **서비스 이름이 곧 주소(호스트명)** 가 된다. (Docker 내부 DNS)

```python
# api/connection.py
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

DATABASE_URL = "mysql+pymysql://root:password@db:3306/fastapi"   # ← localhost 아님!
engine = create_engine(DATABASE_URL)
SessionFactory = sessionmaker(
    bind=engine, autocommit=False, autoflush=False, expire_on_commit=False
)
```

```python
redis_client = redis.from_url("redis://redis:6379", decode_responses=True)
```

| 주소 | api 컨테이너 안에서 의미 |
|---|---|
| `localhost` | **api 컨테이너 자기 자신** |
| `db` | MySQL 컨테이너 |
| `redis` | Redis 컨테이너 |

- 컨테이너끼리만 쓰는 DB/Redis는 `ports`로 호스트에 열 필요가 없다. (내 PC에서 직접 붙어 볼 때만 연다)
- MySQL 안에서 직접 확인할 때: `docker compose exec db mysql -u root -p` → `USE fastapi;` → 테이블 생성/조회 (`alex`, `bob`, `chris` 3건 넣고 확인함)

---

## 5. Volume과 Bind Mount

컨테이너를 지우면 그 안에만 있던 데이터도 같이 사라진다. DB가 `down` 한 번에 초기화되면 곤란하니까, 데이터를 컨테이너 **바깥**에 둔다.

| | Named Volume | Bind Mount |
|---|---|---|
| 쓰는 모양 | `local_db:/var/lib/mysql` | `./api:/app` |
| 저장 위치 | Docker가 관리하는 공간 | 내 PC의 실제 폴더 |
| 이번 용도 | MySQL 데이터 유지 | 코드 수정 즉시 반영, 모델 파일 연결 |
| 주의 | `down -v` 하면 볼륨까지 삭제됨 | 마운트한 경로는 이미지에 있던 내용을 **가린다** |

- Bind Mount + `--reload` 조합이면 코드 저장할 때마다 서버가 자동 재시작된다.
- 하지만 **패키지 추가처럼 이미지 자체가 바뀌는 변경은 `--build`로 다시 빌드**해야 한다.
- MySQL의 `MYSQL_DATABASE` 같은 환경변수는 **볼륨이 처음 만들어질 때만** 적용된다. 값을 고쳤는데 반영이 안 되면 볼륨이 이미 있어서다.

---

## 6. LLM을 API에서 바로 부르면 생기는 문제

### 작업 종류부터 구분

| | I/O Bound | CPU/GPU Bound |
|---|---|---|
| 시간이 걸리는 이유 | 남의 응답을 **기다림** | 내가 **계산**하느라 바쁨 |
| 예시 | DB 조회, Redis 통신, 외부 API 호출 | 모델 추론, 이미지 처리 |
| `async/await` 효과 | ✅ 기다리는 동안 다른 요청 처리 | ❌ 계산 중엔 양보할 틈이 없음 |

### FastAPI 핸들러에서 Llama를 직접 호출하면
1. **상태 충돌 (Race Condition)** — LLM은 추론 중 KV Cache, context 같은 내부 상태를 쓴다. 이 모델 인스턴스가 동시 접근에 안전하다는 보장이 없어서, 요청 두 개가 겹치면 답변이 섞이거나 앞 요청 문맥이 끼어들 수 있다. (학습된 가중치가 바뀌는 건 아님)
2. **서버 막힘** — 추론은 CPU를 오래 붙잡는다. 그동안 다른 요청 응답이 늦어진다.
3. **메모리** — 모델이 RAM/VRAM을 크게 차지한다. 요청마다 로딩하면 더 심해진다.

### 해결 아이디어
> **"모델은 한 번에 한 작업만, 순서대로."**
> 요청 받는 쪽과 모델 돌리는 쪽을 **별도 프로그램(컨테이너)** 으로 나누고, 그 사이에 대기열(Queue)을 둔다.

🏥 **병원 접수로 비유하면**

| 구성 | 병원 | 역할 |
|---|---|---|
| FastAPI | 접수 창구 | 환자(요청) 받고 **대기번호(task_id)** 발급 |
| Redis Queue | 대기 명단 | 접수 순서대로 줄 세우기 |
| Worker + Llama | 진료실 의사 | 명단에서 한 명씩 불러 진료(추론). 한 번에 한 명만 |
| Redis Pub/Sub | 호출 전광판 | "37번 진료 끝" → 37번을 기다리던 창구가 환자에게 결과 전달 |

⚠️ 큐가 추론을 **빠르게** 해주는 건 아니다. 안전하게 줄을 세울 뿐이라 요청이 몰리면 대기 시간이 길어진다. 그때는 의사(Worker)를 늘린다 → `docker compose up -d --scale worker=2` (대신 모델이 그만큼 메모리를 더 먹는다)

---

## 7. Redis 실습

**Re**mote **Di**ctionary **S**erver. 파이썬 dict처럼 `key: value`로 RAM에 저장하는 인메모리 DB.
파이썬 dict는 그 프로그램 안에서만 쓰지만, Redis는 **별도 서버**라서 api와 worker가 같이 쓸 수 있다 → 두 프로그램 사이의 **우편함** 역할.

```bash
docker compose exec redis redis-cli
127.0.0.1:6379> PING
PONG
```

> 프롬프트가 `127.0.0.1:6379>` 이면 Redis 명령만 된다. `cd`, `docker` 치면 `ERR unknown command`. 나가려면 `exit`.

### 7-1. Key-Value

```redis
SET name alex      # OK
GET name           # "alex"
SET age 20
INCR age           # (integer) 21
DECR age           # (integer) 20   ← DEC, DECS 아님
DEL age            # (integer) 1    삭제한 키 개수
GET age            # (nil)          Redis는 NULL 대신 nil
```

### 7-2. Queue (LPUSH + RPOP)

FIFO(먼저 온 사람 먼저)가 되려면 **넣는 쪽과 빼는 쪽이 반대**여야 한다.

```redis
LPUSH queue job1
LPUSH queue job2
LPUSH queue job3      # 리스트: [job3, job2, job1]
RPOP queue            # "job1"
RPOP queue            # "job2"
RPOP queue            # "job3"
RPOP queue            # (nil)  비었음
```

```
 LPUSH →  [ job3 | job2 | job1 ]  → RPOP
 (왼쪽에 넣고)                    (오른쪽에서 뺀다)
```

| 조합 | 결과 |
|---|---|
| `LPUSH` + `RPOP` | 줄 서기 (FIFO) ✅ |
| `LPUSH` + `LPOP` | 마지막에 넣은 게 먼저 (스택, LIFO) |

- `queue`는 명령어가 아니라 **리스트 키 이름**이다. 코드에서는 `task_queue`를 쓴다.
- 같은 값을 두 번 넣으면 두 번 다 들어간다 (중복 허용).
- `LRANGE queue 0 -1` 전체 보기, `LLEN queue` 길이.
- Worker는 `BRPOP`을 쓴다. 비어 있으면 **들어올 때까지 기다렸다가** 꺼낸다 → 계속 "있어?" 물어보며 CPU 낭비 안 함.

### 7-3. Pub/Sub (PUBLISH + SUBSCRIBE)

터미널 **두 개**(서로 다른 연결)로 실습. 맥 기본 터미널의 화면 분할은 같은 세션이라 안 되고, 새 탭이나 VS Code 터미널 분할을 써야 한다.

```redis
# 터미널 A (구독자)
SUBSCRIBE news
# 1) "subscribe"  2) "news"  3) (integer) 1

# 터미널 B (발행자)
PUBLISH news hello      # (integer) 1  ← 받은 구독자 수

# 터미널 A에 도착
# 1) "message"  2) "news"  3) "hello"
```

- 구독자가 없을 때 `PUBLISH` 하면 `0`이 나오고 **메시지는 그냥 사라진다.** 나중에 구독해도 못 받는다.

### Queue vs Pub/Sub 한눈에

| | Queue | Pub/Sub |
|---|---|---|
| 명령 | `LPUSH` / `BRPOP` | `PUBLISH` / `SUBSCRIBE` |
| 누가 받나 | 꺼내 간 **한 명** | 그 순간 듣고 있던 **모두** |
| 저장 | 꺼낼 때까지 남아 있음 | 저장 안 함 (놓치면 끝) |
| 이번 설계 | FastAPI → Worker **작업 전달** | Worker → FastAPI **결과 전달** |

> 📌 그래서 FastAPI는 **작업을 넣기 전에 결과 채널부터 구독**해야 한다. 순서가 반대면 Worker가 빨리 끝냈을 때 결과를 흘려버린다.

---

## 8. API / Worker 분리 구조

### 전체 흐름

```mermaid
sequenceDiagram
    participant C as Client
    participant A as FastAPI (api)
    participant R as Redis
    participant W as Worker (Llama)
    C->>A: POST /llama {"user_prompt": "..."}
    A->>A: task_id = uuid4()
    A->>R: SUBSCRIBE task_id  (먼저 구독!)
    A->>R: LPUSH task_queue {task_id, prompt}
    W->>R: BRPOP task_queue (대기 중이었음)
    R-->>W: {task_id, prompt}
    Note over W: 모델 추론 (독점 사용)
    W->>R: PUBLISH task_id 답변
    R-->>A: 답변 수신 (await 하던 코루틴 깨어남)
    A-->>C: HTTP 응답
```

### 폴더 구조

```
08_docker/
├── docker-compose.yml
├── api/
│   ├── Dockerfile
│   ├── main.py
│   └── connection.py
└── worker/
    ├── Dockerfile
    ├── .dockerignore      # models/ 제외
    ├── main.py
    └── models/            # Llama .gguf (약 800MB)
```

api와 worker는 **하는 일도, 필요한 패키지도 달라서** Dockerfile과 Build Context를 따로 둔다.

### Dockerfile 비교

```dockerfile
# worker/Dockerfile
FROM python:3.14
WORKDIR /app
COPY . .
RUN pip install llama-cpp-python redis
CMD ["python", "-u", "main.py"]
```

| | api | worker |
|---|---|---|
| 베이스 | `python:3.14-slim` | `python:3.14` (full) |
| 이유 | 컴파일 필요 없는 패키지뿐 | `llama-cpp-python`은 설치할 때 C++ 컴파일 → slim엔 컴파일러가 없어서 실패 |
| COPY | `main.py`만 | 폴더 전체 (단, `.dockerignore`로 models 제외) |
| CMD | `fastapi run --reload` | `python -u main.py` (`-u`: print가 버퍼 없이 바로 로그에 찍힘) |

### 모델 파일은 이미지에 넣지 않는다

```text
# worker/.dockerignore
models/
```

800MB 모델을 이미지에 구우면 빌드할 때마다 느리고 이미지도 무거워진다. 빌드에서는 빼고, **실행할 때 Bind Mount로 연결**해서 읽는다.

### docker-compose.yml (현재까지)

```yaml
services:
  api:
    build: ./api
    ports:
      - "9000:8000"
    volumes:
      - ./api:/app

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: password   # 실습용. 실제로는 .env로 분리
      MYSQL_DATABASE: fastapi
    volumes:
      - local_db:/var/lib/mysql

  redis:
    image: redis:8

  worker:
    build: ./worker
    volumes:
      - ./worker/models:/app/models   # 모델은 실행 시 연결

volumes:
  local_db:
```

> 💡 api Dockerfile은 `main.py`만 COPY하지만, `./api:/app` 바인드 마운트가 폴더 전체를 덮어주기 때문에 개발 중엔 `connection.py`도 보인다. 마운트 없이 배포할 땐 `COPY . .`로 바꿔야 한다.

### Worker 컨테이너가 바로 꺼진 이유

프로그램은 **코드 끝까지 가면 종료**되고, 컨테이너는 **안의 프로그램이 살아 있는 동안만** 켜져 있다.
- api: `fastapi run`이 요청을 계속 기다리는 루프를 돌아서 안 꺼짐
- worker: `print("Worker")` 한 줄 실행하고 끝 → 컨테이너도 종료(`Exited`)

→ Worker는 `while True` + `BRPOP`으로 **직접 대기 루프**를 만들어야 한다.

---

## 9. 코드 진행 상황

### ✅ api/main.py — 수업에서 Enqueue까지 작성

```python
import json
import uuid

import redis
from fastapi import FastAPI, Body

redis_client = redis.from_url(
    "redis://redis:6379",      # 프로토콜://서비스이름:포트
    decode_responses=True,     # b"hi" 대신 "hi"(str)로 받기
)

app = FastAPI(title="도커 컨테이너 서버")


@app.post("/llama", summary="Llama 호출 API")
def llama_chat_handler(user_prompt: str = Body(embed=True)):
    # [0] 요청마다 겹치지 않는 번호표
    task_id = str(uuid.uuid4())

    # [1] 작업을 대기열에 등록 (dict → JSON 문자열)
    task = {"task_id": task_id, "prompt": user_prompt}
    redis_client.lpush("task_queue", json.dumps(task))

    # [2] 결과 채널에서 기다리기  → 다음 시간
    # [3] 클라이언트에 응답        → 다음 시간
```

| 코드 | 의미 |
|---|---|
| `uuid.uuid4()` | 랜덤 기반 ID. 동시에 여러 명이 요청해도 결과를 정확한 사람에게 돌려주는 열쇠 |
| `Body(embed=True)` | `{"user_prompt": "..."}` 형태 JSON으로 받기 |
| `json.dumps` / `json.loads` | dict ↔ 문자열 변환 (Redis엔 dict를 그대로 못 넣음) |
| `POST` 사용 | 요청 Body를 받는 API라 GET보다 POST가 맞다 |

### 🔜 다음 시간에 채울 부분 (예습용으로 정리한 예상 코드 — 아직 실행 안 해봄)

**api 쪽** — 구독 → 등록 → 대기 순서. `await`를 쓰려면 `redis.asyncio`로 바꿔야 한다.

```python
import asyncio
import redis.asyncio as aioredis

redis_client = aioredis.from_url("redis://redis:6379", decode_responses=True)

@app.post("/llama")
async def llama_chat_handler(user_prompt: str = Body(embed=True)):
    task_id = str(uuid.uuid4())

    pubsub = redis_client.pubsub()
    await pubsub.subscribe(task_id)                      # [0] 먼저 구독
    await redis_client.lpush(
        "task_queue", json.dumps({"task_id": task_id, "prompt": user_prompt})
    )                                                     # [1] 작업 등록

    async def wait_result():
        async for message in pubsub.listen():            # [2] 결과 대기
            if message["type"] == "message":
                return message["data"]

    try:
        answer = await asyncio.wait_for(wait_result(), timeout=60)
    finally:
        await pubsub.unsubscribe(task_id)
        await pubsub.aclose()

    return {"answer": answer}                            # [3] 응답
```

**worker 쪽** — 모델은 한 번만 로딩, 나머지는 무한 반복.

```python
import json
import redis
from llama_cpp import Llama

redis_client = redis.from_url("redis://redis:6379", decode_responses=True)

# [1] 모델 로딩 (한 번만)
llm = Llama(model_path="./models/모델파일.gguf", verbose=False)
print("Worker ready")

while True:
    # [2] 작업 꺼내기 (비어 있으면 대기)
    _, raw = redis_client.brpop("task_queue")
    task = json.loads(raw)

    # [3] 추론
    result = llm.create_chat_completion(
        messages=[{"role": "user", "content": task["prompt"]}]
    )
    answer = result["choices"][0]["message"]["content"]

    # [4] 결과 발행
    redis_client.publish(task["task_id"], answer)
```

> ⚠️ 한계도 기억해 두기: `BRPOP`은 꺼내는 순간 큐에서 지워져서 Worker가 추론 중 죽으면 그 작업은 사라진다. Pub/Sub도 저장을 안 해서 API 연결이 끊기면 결과를 잃는다. 실제 서비스라면 재시도, 결과 저장, 타임아웃 설계가 더 필요하다.

---

## 10. 트러블슈팅 기록

| 증상 | 원인 | 해결 |
|---|---|---|
| `No such container: docker-redis-1` | 내 폴더명은 `08_docker` → 컨테이너명이 다름 | `docker compose exec redis redis-cli` |
| `no configuration file provided: not found` | compose 파일 없는 폴더에서 실행 | `cd 08_docker` 후 실행 (`pwd`, `ls`로 확인) |
| `FROM requires either one or three arguments` | `FROM python: 3.14` 콜론 뒤 공백 | `FROM python:3.14` |
| `services.image must be a mapping` | YAML 들여쓰기 계층 틀림 | `services` → 서비스명 → `image` 순서로 정렬 |
| `Unknown database 'fastapi'` | `MYSQL_DATABASE:: fastapi` 콜론 두 개 | 고친 뒤 `down` → `up` (볼륨 있으면 `down -v` 필요할 수도) |
| `No database selected` | DB 선택 없이 `CREATE TABLE` | `USE fastapi;` |
| `docker exec -t` 후 입력 안 됨 | `-i` 누락 | `docker exec -it` |
| worker 상태 `Exited` | 코드가 끝나서 프로세스 종료 | `while True` + `brpop` 루프 |
| worker 파일명 `dockerfile` | 맥은 대소문자 무시, 리눅스는 구분 | `Dockerfile`로 통일 |
| `ERR unknown command 'cd'` | redis-cli 안에서 셸 명령 | `exit` 후 실행 |
| `ERR unknown command 'DECS'` | 오타 | `DECR` |
| `PUBLISH` 결과 `0` | 구독자 없음 | 다른 터미널에서 먼저 `SUBSCRIBE` |
| VS Code에서 `redis` 노란 밑줄 | 로컬 파이썬에 패키지 없음 (컨테이너 안엔 있음) | 실행엔 문제 없음. 거슬리면 로컬에도 설치 |
| `__pycache__` 폴더 생김 | 파이썬 바이트코드 캐시 | 정상. `.gitignore`에 추가 |

---

## 11. 스스로 점검

<details>
<summary>Q1. 이미지와 컨테이너의 차이는?</summary>

이미지는 실행 환경이 담긴 읽기 전용 틀이고, 컨테이너는 그 이미지를 실제로 실행한 프로세스다. 이미지 하나로 컨테이너 여러 개를 만들 수 있다.
</details>

<details>
<summary>Q2. RUN과 CMD는 언제 실행될까?</summary>

`RUN`은 이미지를 **빌드할 때** 한 번, `CMD`는 컨테이너가 **시작될 때마다** 실행된다.
</details>

<details>
<summary>Q3. 컨테이너 안에서 DB 주소를 localhost가 아니라 db로 쓰는 이유는?</summary>

컨테이너마다 localhost는 자기 자신이다. 같은 compose 네트워크의 다른 컨테이너는 서비스 이름으로 찾는다.
</details>

<details>
<summary>Q4. Named Volume과 Bind Mount는 각각 언제 썼나?</summary>

Named Volume은 MySQL 데이터를 `down` 후에도 유지하려고, Bind Mount는 코드 수정을 바로 반영하고 모델 파일을 이미지 밖에서 연결하려고 썼다.
</details>

<details>
<summary>Q5. FastAPI에서 Llama를 바로 부르면 안 되는 이유 두 가지는?</summary>

① 모델이 동시 접근에 안전하지 않아 내부 상태가 섞일 수 있다. ② 추론이 CPU Bound라 그동안 다른 요청이 밀린다.
</details>

<details>
<summary>Q6. LPUSH로 넣고 LPOP으로 꺼내면?</summary>

마지막에 넣은 게 먼저 나오는 스택(LIFO)이 된다. 줄 서기를 하려면 RPOP.
</details>

<details>
<summary>Q7. 결과는 왜 Queue가 아니라 Pub/Sub으로 받고, 왜 구독을 먼저 해야 할까?</summary>

결과는 그 task_id를 기다리는 요청 하나만 받으면 되고, 이미 기다리는 중이라 바로 전달받으면 된다. Pub/Sub은 저장하지 않아서 구독 전에 발행된 메시지는 사라지기 때문에 작업 등록 전에 구독해야 한다.
</details>

<details>
<summary>Q8. worker 이미지만 slim이 아닌 이유는?</summary>

`llama-cpp-python`이 설치될 때 C++ 컴파일을 하는데 slim 이미지에는 컴파일러가 없다.
</details>

<details>
<summary>Q9. Queue를 쓰면 추론이 빨라질까?</summary>

아니다. 안전하게 순서대로 처리할 뿐이다. 처리량을 늘리려면 Worker(모델 인스턴스)를 늘려야 하고, 그만큼 메모리가 든다.
</details>

---

### ✍️ 느낀 점
Docker를 처음엔 "설치 편하게 해주는 도구" 정도로 생각했는데, 이번 실습으로 **서비스를 역할별로 쪼개고 서로 연결하는 설계 도구**라는 걸 알게 됐다. 특히 LLM처럼 무거운 작업을 API 서버에서 떼어내 Worker로 보내는 구조는, 앞으로 헬스케어 AI 모델을 서비스로 만들 때도 그대로 쓸 수 있을 것 같다. 다음 시간에는 Worker를 완성해서 실제로 질문 → 답변이 돌아오는 것까지 확인해 보고 싶다.
