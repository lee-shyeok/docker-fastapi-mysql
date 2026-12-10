# 💬 FastAPI LLM 대화 서버 (Docker · MySQL · Redis)

Docker Compose 위에서 FastAPI, MySQL, Redis, Celery를 하나씩 붙여 가며 만든 **대화 기록 기반 LLM 챗봇 API**입니다.
4일 동안 단계별로 기능을 쌓으며 백엔드 구성 요소를 학습한 개인 프로젝트입니다.

## 🛠 기술 스택

`Python` `FastAPI` `SQLAlchemy (async)` `MySQL` `Redis` `Celery` `OpenAI API` `Docker Compose`

## 📅 단계별 진행

| 단계 | 내용 |
|---|---|
| Day 1 | Docker 기반 FastAPI + MySQL 환경 구성 |
| Day 2 | SQLAlchemy로 MySQL 연동 |
| Day 3 | Redis 메시지 큐와 Celery 워커 추가 |
| Day 4 | 대화방 단위 채팅 기능, 비동기 DB, 이전 대화를 반영하는 LLM 호출 |

## ✨ 주요 기능

- **대화방 생성** 후, 메시지를 보내면 그 대화방의 **이전 메시지 전체를 함께 LLM에 전달**해 문맥을 이어 가는 답변 생성
- 사용자 메시지와 AI 답변을 모두 MySQL에 저장하고 조회
- `aiomysql` 기반 **비동기 DB 세션**
- Docker Compose **healthcheck**로 MySQL·Redis가 준비된 뒤에 API 서버가 시작되도록 구성

## 🏗 구성

```mermaid
flowchart LR
    C[Client] --> W[FastAPI<br/>web]
    W --> DB[(MySQL)]
    W --> L[OpenAI API]
    K[Celery<br/>worker] --> R[(Redis)]
```

## 📡 API

| Method | Path | 설명 |
|---|---|---|
| POST | `/conversations` | 새 대화방 생성 |
| POST | `/conversations/{conv_id}/messages` | 메시지 전송 → 이전 대화를 포함해 LLM 답변 생성 |
| GET | `/conversations/{conv_id}/messages` | 대화 기록 조회 |

## ▶ 실행 방법

```bash
cp .env.example .env   # OPENAI_API_KEY를 본인 키로 수정
docker compose up -d --build
# API 문서: http://localhost:8000/docs
```

## 🔍 배운 점 · 개선할 점

- 컨테이너 사이의 **실행 순서**는 `depends_on`만으로는 보장되지 않아, healthcheck 조건을 함께 써야 한다는 것을 확인함
- Celery 워커는 큐 연결까지만 구성했고, 아직 API에서 작업을 넘기지는 않음 → LLM 호출을 워커로 옮겨 응답 대기 시간을 줄이는 것이 다음 단계
- 대화가 길어지면 전체 기록을 매번 보내므로 토큰 사용량이 늘어남 → 최근 N개만 보내거나 요약하는 방식으로 개선 가능
