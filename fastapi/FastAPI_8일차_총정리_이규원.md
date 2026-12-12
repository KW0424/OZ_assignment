# 🚦 FastAPI 총 정리

> **작성자**: 이규원 · OZ AI 헬스케어 부트캠프 · 개인 과제


---



```text
 [클라이언트]
     │  ① 요청 도착 ─────────── 라우팅, 데코레이터, 경로 순서
     ▼
 [FastAPI 입구]
     │  ② 입력 검사 ─────────── Path / Query / Body, 타입 힌트, Pydantic
     ▼
 [핸들러 함수]
     │  ③ DB 다녀오기 ───────── SQLAlchemy, Session, Depends
     │  ④ 기다리는 시간 다루기 ── 동기/비동기, 이벤트 루프, 스레드 풀
     │  ⑤ AI에게 물어보기 ───── 로컬 LLM(llama-cpp), OpenAI API
     ▼
 [응답 출구]
     │  ⑥ 응답 내보내기 ─────── response_model, 상태 코드, 예외, 스트리밍
     ▼
 [응답 이후]
        ⑦ 뒷일 처리 ─────────── BackgroundTasks
```

| 정거장 | 배운 날 | 한 문장 요약 |
| :---: | :---: | :--- |
| ① 요청 도착 | 1~2일차 | 주소 + 메서드가 맞는 함수를 위에서부터 찾는다 |
| ② 입력 검사 | 1~3일차 | 타입 힌트가 곧 검사 규칙이고, 틀리면 함수 실행 전에 422 |
| ③ DB 다녀오기 | 3~4, 6일차 | 클래스=테이블, 세션은 FastAPI가 빌려주고 회수 |
| ④ 기다림 다루기 | 5~6일차 | 비동기는 "빨라지는 것"이 아니라 "기다리는 동안 딴 일 하기" |
| ⑤ AI에게 묻기 | 6~8일차 | 모델은 서버 켤 때 한 번만 올리고, 기억은 매번 다시 넣어준다 |
| ⑥ 응답 내보내기 | 2~3, 7일차 | 약속한 모양만 내보내고, 길면 조각내서 흘려보낸다 |
| ⑦ 뒷일 처리 | 4일차 | 응답 먼저, 덜 중요한 일은 나중에 |

---

## ① 요청 도착 — "이 요청은 누가 처리하지?"

### 핵심 개념
- **FastAPI** = 파이썬으로 API 서버를 만드는 프레임워크. 타입 힌트 기반 자동 검증 + 자동 문서(`/docs`)가 강점.
- **데코레이터 `@app.get("/posts")`** = 아래 함수를 "`GET /posts` 담당"으로 등록하는 이름표.
- **REST 스타일**: 자원은 복수 명사(`/posts`), 행동은 HTTP 메서드로 구분.

| 메서드 | 하는 일 | 성공 코드 |
| --- | --- | --- |
| GET | 조회 | 200 |
| POST | 생성 | 201 |
| PUT | 전체 교체 | 200 |
| PATCH | 일부 수정 | 200 |
| DELETE | 삭제 | 204 |

### 내가 꼭 기억할 규칙: 경로는 위에서부터 매칭된다

```python
# ❌ 이렇게 쓰면 /posts/search 가 post_id="search" 로 잡혀서 422
@app.get("/posts/{post_id}")
def get_post(post_id: int): ...

@app.get("/posts/search")
def search(q: str): ...
```

```python
# ✅ 고정 경로를 먼저, 변수 경로를 나중에
@app.get("/posts/search")
def search(q: str): ...

@app.get("/posts/{post_id}")
def get_post(post_id: int): ...
```

### 실행 환경 (맥북 기준)

```bash
python3.14 -m venv .venv
source .venv/bin/activate
pip install "fastapi[standard]"
fastapi dev          # http://127.0.0.1:8000/docs 에서 Swagger 테스트
```

---

## ② 입력 검사 — "들어온 값을 믿어도 될까?"

### 값이 들어오는 세 가지 문

FastAPI는 **함수 매개변수만 보고** 값이 어디서 오는지 판단한다.

| 매개변수 조건 | 판단 결과 | 예시 요청 |
| --- | --- | --- |
| 이름이 경로의 `{ }`와 같다 | **Path** | `/posts/3` |
| 경로에 없고 `int`, `str` 같은 기본 타입이다 | **Query** | `/posts/search?q=fastapi` |
| `BaseModel`을 상속한 클래스 타입이다 | **Body (JSON)** | `{"title": "...", "content": "..."}` |

### 검사 도구 모음

```python
from fastapi import Path, Query, Body
from pydantic import BaseModel, Field

post_id: int = Path(ge=1)                 # 1 이상
q: str = Query(min_length=2)              # 2글자 이상
user_prompt: str = Body(embed=True)       # {"user_prompt": "..."} 형태로 받기

class CreatePostRequest(BaseModel):
    title: str = Field(examples=["Python"])          # Swagger 예시값
    content: str

class UpdatePostRequest(BaseModel):
    title: str | None = None              # = None 까지 써야 '안 보내도 되는' 값
    content: str | None = None
```

| 비교 키워드 | 기억법 |
| --- | --- |
| `ge` / `le` | **e**(equal) 있음 → 이상 / 이하 |
| `gt` / `lt` | e 없음 → 초과 / 미만 |

### 내가 헷갈렸던 포인트
- `str | None`만 쓰면 **여전히 필수값**이다. 기본값 `= None`을 줘야 생략 가능해진다.
- 기본값이 `"default"` 같은 문자열이면 "사용자가 진짜 default라고 쓴 것"과 "안 보낸 것"을 구분 못 한다 → 그래서 `None`.
- 기본값 있는 매개변수 뒤에 기본값 없는 매개변수가 오면 문법 에러 → `body: UpdatePostRequest = Body()`로 순서를 지킨다.
- **Pydantic은 객체를 만드는 순간 검사**한다. 타입이 틀리면 객체 자체가 안 만들어진다(`ValidationError`). FastAPI의 422는 이 위에서 동작한다.

---

## ③ DB 다녀오기 — "서버를 꺼도 데이터가 남으려면?"

### 왜 DB인가
리스트에 저장한 글은 서버를 재시작하면 사라진다. RAM은 프로그램이 끝나면 돌려줘야 하는 공간이라서, 오래 남길 데이터는 디스크 위의 DB에 저장해야 한다.

### ORM 대응표

| 파이썬 쪽 | DB 쪽 |
| --- | --- |
| 클래스 `Post` | 테이블 `posts` |
| 속성 `Post.title` | 컬럼 `title` |
| 인스턴스 `Post(...)` | 행(row) 1줄 |

### 파일 역할 나누기

```text
connection.py   → 엔진 + 세션 공장 + get_session  (DB와 연결)
model.py        → Base + Post 모델                (테이블 설계)
main.py         → API 핸들러                      (요청 처리)
```

```python
# connection.py (동기 버전)
engine = create_engine("sqlite:///./app.db", echo=True)   # 로컬 파일은 슬래시 3개
SessionFactory = sessionmaker(bind=engine, autocommit=False,
                              autoflush=False, expire_on_commit=False)

def get_session():
    with SessionFactory() as session:
        yield session          # 빌려주고 → 요청 끝나면 with 탈출 → close
```

### CRUD 동작을 한 장으로

| API | 핵심 코드 | 포인트 |
| --- | --- | --- |
| 전체 조회 | `session.execute(select(Post)).scalars().all()` | 여러 개 → `scalars().all()` |
| 검색 | `select(Post).where(or_(Post.title.contains(q), Post.content.contains(q)))` | SQL `LIKE '%q%'`로 바뀜 |
| 상세 조회 | `session.execute(select(Post).where(Post.id == post_id)).scalar()` | 0 또는 1개 → 없으면 `None` → 404 |
| 생성 | `session.add(new_post)` → `session.commit()` | 새 객체라 `add` 필요 |
| 수정 | `post.title = ...` → `session.commit()` | 세션이 이미 관리 중인 객체라 `add` 불필요 |
| 삭제 | `session.delete(post)` → `session.commit()` | 204, 반환 내용 없음 |

### 세션 관리가 진화한 과정
`session.close()` 직접 호출 → `with` 문으로 자동 종료 → **`Depends(get_session)`** 으로 FastAPI에 위임.
마지막 방식이 중복이 없고 닫는 걸 잊을 일도 없어서 실무 표준이다.

---

## ④ 기다리는 시간 다루기 — "DB 응답을 기다리는 동안 서버는 뭘 하지?"

### 한 줄 정의
- **동기**: 앞 일이 끝나야 다음 일.
- **비동기**: 기다리는 동안 실행권을 내놓고 다른 일을 처리.
- **I/O**: 내 프로그램 바깥(DB, 외부 API, 파일)과 주고받는 작업 → 비동기가 효과 있는 곳.

### asyncio 3종 세트

```python
import asyncio

async def task(name, sec):                 # 코루틴 함수
    print(f"{name} 시작")
    await asyncio.sleep(sec)               # 여기서 실행권 반납
    print(f"{name} 끝")

async def main():
    await asyncio.gather(task("A", 2), task("B", 2))   # 동시에 등록

asyncio.run(main())                        # 총 약 2초 (동기였다면 4초)
```

| 용어 | 내 말로 정리 |
| --- | --- |
| 코루틴 | 중간에 멈췄다가 이어서 실행할 수 있는 함수. 호출만 하면 실행 안 되고 객체만 나온다 |
| `await` | "여기서 기다릴 테니 다른 애 먼저 돌려" 표시. `async def` 안에서, awaitable 앞에만 |
| 이벤트 루프 | 누가 대기 중이고 누가 실행 가능한지 관리하는 진행자. **절대 막히면 안 됨** |
| 블로킹 | 실행권을 쥔 채 오래 붙잡는 것 (`async def` 안의 `time.sleep()` 등) |

### FastAPI에서의 선택 기준

```text
핸들러 안에서 하는 일이...
 ├─ 비동기 라이브러리로 I/O (aiosqlite, AsyncOpenAI) ──→ async def + await
 ├─ 동기 라이브러리로 I/O 또는 CPU 계산 (llama-cpp) ───→ def  (스레드 풀이 대신 실행)
 └─ async def 안인데 동기 함수를 꼭 써야 함 ──────────→ await run_in_threadpool(func, arg)
```

- `def` 핸들러는 스레드 풀(기본 **40개**)에서 돌아서 이벤트 루프를 막지 않는다.
- 스레드 수는 `lifespan`에서 `anyio.to_thread.current_default_thread_limiter().total_tokens`로 조절. 너무 늘리면 메모리 부족 위험.
- **`async def`를 붙이기만 하고 안에서 동기 I/O를 쓰면 오히려 `def`보다 느려진다.**

### 비동기 DB 전환 체크리스트

| 바꿀 곳 | 동기 | 비동기 |
| --- | --- | --- |
| URL | `sqlite:///./app.db` | `sqlite+aiosqlite:///./app.db` |
| 엔진 | `create_engine` | `create_async_engine` |
| 세션 공장 | `sessionmaker` | `async_sessionmaker` |
| 세션 함수 | `def` + `with` | `async def` + `async with` |

`await`는 **실제 DB 통신이 일어나는 곳에만**: `execute`, `commit`, `delete` ⭕ / `select()`, `scalars()`, `add()`, 속성 변경 ❌

> ⭐ 비동기는 요청 1개의 응답 시간을 줄이지 않는다. 동시에 들어온 여러 요청을 겹쳐 처리해서 **전체 처리량**을 늘린다.

---

## ⑤ AI에게 물어보기 — "모델을 API로 감싸려면?"

### 로컬 LLM 준비물

| 단계 | 도구 | 비고 |
| --- | --- | --- |
| 모델 고르기 | `Llama-3.2-1B-Instruct` | 10억 파라미터, 질문·지시를 따르도록 조정된 Instruct 버전 |
| 가볍게 만들기 | 양자화 → `Q4_K_M.gguf` | 정밀도를 낮춰 노트북 CPU에서도 실행 가능 |
| 내려받기 | `huggingface_hub` → `hf auth login` → `hf download` | `./models` 폴더에 저장 |
| 실행 엔진 | `llama-cpp-python` | C++ 엔진 `llama.cpp`를 파이썬에서 사용 |

### LLM에 대해 새로 알게 된 것
- LLM은 앞 문맥을 보고 **다음 토큰을 확률로 예측**해서 하나씩 이어 붙인다.
- 메시지 역할: `system`(규칙) / `user`(질문) / `assistant`(이전 답변).
- `temperature`: 낮으면 같은 질문에 비슷한 답, 높으면 다양하지만 엉뚱해질 위험.
- `max_tokens`: 답변 길이 상한. `n_ctx`: 한 번에 볼 수 있는 문맥 크기.
- 1B 모델은 틀린 사실을 자신 있게 말하기도 한다(할루시네이션). 품질은 더 큰 모델로 교체해서 올린다.

### 서버에 올릴 때 3가지 장치

```python
@asynccontextmanager
async def lifespan(app):
    app.state.llm = Llama(model_path="./models/Llama-3.2-1B-Instruct-Q4_K_M.gguf",
                          n_ctx=4096, n_threads=2, verbose=False, chat_format="llama-3")
    yield                                      # ← 서버 켜질 때 1번만 로딩

app = FastAPI(title="LLM 추론 API", lifespan=lifespan)

def get_llm(request: Request):                 # app.state 에서 꺼내 주입
    return request.app.state.llm
```

1. **`lifespan`**: 무거운 모델을 요청마다가 아니라 서버 시작 시 한 번만 올린다.
2. **`app.state`**: 전역 변수 대신 앱 공식 저장소에 모델을 보관한다.
3. **`Depends(get_llm)`**: 핸들러는 모델을 받아 쓰기만 한다.

### LLM은 기억이 없다
"방금 뭐라고 했지?"에 답하려면 **이전 대화를 매번 `messages`에 같이 보내야** 한다.
실서비스에서는 대화는 DB에 저장하고, 모델에는 최근 대화 + 예전 대화 요약만 넣어서 토큰을 아낀다.

### OpenAI API (8일차)

| | 로컬 LLM | OpenAI API |
| --- | --- | --- |
| 계산하는 곳 | 내 CPU | OpenAI 서버 |
| 작업 성격 | CPU Bound | I/O Bound (네트워크 대기) |
| 핸들러 | `def` | `async def` + `AsyncOpenAI` |

- API 키는 `.env`에 두고 `pydantic-settings`로 읽는다. **`.env`는 반드시 `.gitignore`에.**
- `responses.parse(..., text_format=모델클래스)`로 답변 모양을 Pydantic 클래스로 고정할 수 있다.

---

## ⑥ 응답 내보내기 — "무엇을, 어떤 모양으로 돌려줄까?"

### response_model = 출구 검문소
- 약속한 필드가 빠지면 → **500** (서버 잘못이니까)
- 약속에 없는 필드(내부 메모 등)가 섞이면 → **자동으로 빼고** 보냄 (보안)
- 여러 개는 `response_model=list[PostResponse]`, 하나는 `response_model=PostResponse`

### 상태 코드 지정 위치

| 상황 | 어디에 쓰나 | 예 |
| --- | --- | --- |
| 성공 | 데코레이터 `status_code=` | `@app.post(..., status_code=201)` |
| 실패 | 함수 안 `raise` | `raise HTTPException(status_code=404, detail="존재하지 않는 게시물입니다.")` |

| 404 | 422 | 500 |
| --- | --- | --- |
| 찾는 게 없음 | 보낸 값이 규칙 위반 | 서버 코드 문제 |

### 스트리밍 — 다 만들 때까지 안 기다리기

**배치**는 답이 끝날 때까지 기다렸다가 한 번에, **스트리밍**은 토큰이 나오는 대로 바로 보낸다.
첫 글자가 보이기까지의 시간(**TTFT**)이 확 줄어서 체감 속도가 좋아진다.

```python
def token_generator():
    response = llm.create_chat_completion(messages=context, stream=True,
                                          max_tokens=256, temperature=0.7)
    answer = ""
    for chunk in response:
        token = chunk["choices"][0]["delta"].get("content")   # content 없는 조각 대비
        if token:
            answer += token
            yield token                                       # 하나 주고 일시정지
    context.append({"role": "assistant", "content": answer})  # 다 끝나면 기록

return StreamingResponse(token_generator(), media_type="text/event-stream")  # 괄호 필수
```

| `return` | `yield` |
| --- | --- |
| 값 주고 함수 **종료** | 값 주고 **일시정지**, 다음 `next()` 때 이어서 |

테스트는 Swagger 대신 터미널에서 (Swagger는 다 모아서 보여줌):

```bash
curl -N -X POST http://127.0.0.1:8000/chats \
  -H "Content-Type: application/json" \
  -d '{"user_prompt": "Python이 뭐야?"}'
```

---

## ⑦ 뒷일 처리 — "응답 다 보낸 뒤에 할 일"

```python
@app.post("/posts", status_code=201)
def create_post(body: CreatePostRequest, background_tasks: BackgroundTasks,
                session=Depends(get_session)):
    ...
    background_tasks.add_task(send_email, ["a@example.com"])   # 함수와 인자를 분리
    return new_post                                            # 응답은 바로 나감
```

| ⭕ 맡겨도 되는 일 | ❌ 맡기면 안 되는 일 |
| --- | --- |
| 알림 메일, 가벼운 로그 | 결제, 정산, 포인트 지급 |

이유: 같은 서버 자원을 나눠 쓰고, 실패해도 재시도·추적이 안 된다.

---

## 🧑‍💻 팀 과제에서 직접 써먹은 것

수업과 같은 기간에 팀 저장소(`baej124/teamproject`)에서 **병원 환자관리 + AI 폐렴 예측 서비스**를 단계별로 설계했다. 나는 **팀원 4** 역할이었다.

| 일차 | 팀 과제 | 내가 맡은 부분 | 연결되는 수업 개념 |
| :---: | --- | --- | --- |
| 3일차 | 프로젝트 구조 뜯어보기 (`docs/3일차_프로젝트_뜯어보기.md`) | **4번: SQLAlchemy 모델 작성 + Alembic 마이그레이션** 조사 후 팀원 대상 발표 | ③ ORM, 모델 클래스 |
| 4일차 | ERD(테이블 5개) 보고 `apps/models/`에 모델 분담 작성 → PR → 마이그레이션 (`docs/4일차_db_migration.md`) | 담당 모델 작성, DB 선택 | ③ `Mapped`, `mapped_column`, 파일 분리 |
| 5일차 | User API 설계 (`docs/5일차_USER_API_설계.md`) | **회원 정보 수정 · 비밀번호 변경 API** | ② Optional 필드, ⑥ PATCH·404·422 |
| 6일차 | 환자 진료기록 API 설계 (`docs/6일차_환자관리_API_설계.md`) | **진료기록 목록 조회 · 상세 조회** | ① 경로 순서, ③ `scalars().all()` vs `scalar()` |
| 7일차 | AI 폐렴 예측 API 설계 (`docs/7일차_폐렴예측_API_설계.md`) | **Heatmap (Grad-CAM, `worker/heatmap.py`)** | ⑤ 모델 서빙, ④·⑦ 무거운 작업은 웹 서버와 분리 |
| 8일차 | 프론트 템플릿(`static/`)에 API 연결, 실행 화면 정리 | 팀원 4 화면 캡처 | 전체 흐름 확인 |

### 과제하면서 배운 점

**1. Alembic은 "DB용 Git"이다**
수업에서는 `Base.metadata.create_all()`로 테이블을 한 번에 만들었지만, 팀 프로젝트처럼 모델이 계속 바뀌면 변경 이력을 남겨야 한다.

```bash
alembic init migrations                              # 처음 한 번
alembic revision --autogenerate -m "create tables"   # 모델 변경 → 마이그레이션 파일 생성
alembic upgrade head                                 # 실제 DB에 적용
```

**2. DB 선택은 상황에 맞게**
처음엔 PostgreSQL로 정했다가, 학습용·무료로 진행하려고 **SQLite**로 바꿨다. 수업에서 배운 것처럼 URL만 바꾸면(`sqlite:///` ↔ `postgresql+asyncpg://`) 코드 구조는 그대로 간다.

**3. 수정 API = PATCH + Optional**
회원 정보 수정은 보낸 필드만 바꿔야 해서 수업의 `UpdatePostRequest` 패턴(`str | None = None` + `if`문 여러 개)이 그대로 쓰였다. 비밀번호 변경은 일반 정보 수정과 따로 분리하는 게 안전하다는 것도 설계하면서 알게 됐다.

**4. 목록 vs 상세 조회는 반환 모양부터 다르다**
목록은 `list[...]`, 상세는 단건 + 없으면 404. 수업의 게시물 API 구조가 진료기록에도 똑같이 적용됐다.

**5. 무거운 AI 작업은 `worker/`로 뺀다**
Heatmap(Grad-CAM) 생성은 계산이 무거워서 API 서버가 아니라 별도 `worker`에서 처리하는 구조였다. 4일차에 배운 "BackgroundTasks에 무거운 일 넣지 마라", 5일차의 "CPU 작업은 이벤트 루프를 막는다"가 실제 설계 이유였다.

**6. 협업 흐름**: 각자 브랜치 → 문서/코드 작성 → PR → main(develop) 병합. `.env`와 `*.db`는 올리지 않는다.

---

## 🐛 내 실수 노트 (Before → After)

| # | Before ❌ | After ✅ | 왜 |
| :---: | --- | --- | --- |
| 1 | `/posts/{post_id}`를 `/posts/search`보다 위에 | 고정 경로를 위로 | 위에서부터 매칭 |
| 2 | `title: str \| None` | `title: str \| None = None` | 기본값이 있어야 선택값 |
| 3 | `if title: ... elif content: ...` | `if` 두 개 | 둘 다 보내면 하나가 무시됨 |
| 4 | `posts.remove(post)` 후 return 없음 | 바로 `return` | 아래 404까지 실행됨 |
| 5 | `from fastapi import BackgroundTask` | `BackgroundTasks` | 복수형이 맞음 |
| 6 | `add_task(send_email([...]))` | `add_task(send_email, [...])` | 괄호 붙이면 그 자리에서 실행 |
| 7 | `async def` 안에서 `time.sleep(3)` | `await asyncio.sleep(3)` 또는 `def` | 이벤트 루프 블로킹 |
| 8 | `await session.add(obj)` | `session.add(obj)` | DB 통신이 아니라 메모리 작업 |
| 9 | `delta["content"]` | `delta.get("content")` + `if token:` | 첫/마지막 조각엔 content가 없음 |
| 10 | `StreamingResponse(token_generator)` | `StreamingResponse(token_generator())` | 함수가 아니라 제너레이터 객체를 넘겨야 함 |

---

## ✍️ 셀프 체크 (답은 펼쳐서 확인)

<details>
<summary>Q1. 경로 매개변수, 쿼리 매개변수, Body를 FastAPI는 어떻게 구분할까?</summary>

경로 `{ }`에 이름이 있으면 Path, 없고 기본 타입이면 Query, `BaseModel` 타입이면 Body.
</details>

<details>
<summary>Q2. 422와 500의 차이는?</summary>

422는 클라이언트가 보낸 값이 검증 규칙 위반, 500은 서버가 약속한 응답 모양을 못 지킨 것 같은 서버 쪽 문제.
</details>

<details>
<summary>Q3. PATCH 핸들러에서 session.add()가 필요 없는 이유는?</summary>

DB에서 조회해 온 객체는 이미 세션이 관리하고 있어서, 속성만 바꾸고 commit하면 UPDATE가 실행된다.
</details>

<details>
<summary>Q4. 비동기로 바꾸면 API 하나의 응답 속도가 빨라질까?</summary>

아니다. 요청 1개 시간은 같고, 동시에 여러 요청이 올 때 대기 시간을 겹쳐서 전체 처리량이 늘어난다.
</details>

<details>
<summary>Q5. 로컬 LLM 핸들러는 def, OpenAI 핸들러는 async def인 이유는?</summary>

로컬 LLM은 내 CPU가 계속 계산하는 CPU Bound라 스레드 풀(def)이 맞고, OpenAI는 네트워크 응답을 기다리는 I/O Bound라 async/await가 효과 있다.
</details>

<details>
<summary>Q6. LLM이 이전 대화를 "기억하는 것처럼" 보이게 하는 방법은?</summary>

이전 user/assistant 메시지를 매 요청마다 messages에 같이 넣어 보낸다.
</details>

<details>
<summary>Q7. 모델을 lifespan에서 로딩하는 이유는?</summary>

요청마다 수백 MB 모델을 다시 읽으면 너무 느려서, 서버 시작 시 한 번만 올려 app.state에 두고 재사용한다.
</details>

---

## 🎯 8일을 세 줄로

1. **FastAPI의 핵심은 타입 힌트다.** 입력 검사(Path/Query/Body), 응답 검사(`response_model`), 문서화(`/docs`)가 전부 타입 힌트에서 나온다.
2. **자원은 FastAPI에게 맡긴다.** DB 세션은 `Depends`, 모델은 `lifespan` + `app.state`, 뒷일은 `BackgroundTasks`.
3. **기다림이 있으면 async, 계산이면 def.** 그리고 LLM 응답은 스트리밍으로, 기억은 매번 다시 넣어준다.
