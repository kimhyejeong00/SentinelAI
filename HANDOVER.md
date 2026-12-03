# SentinelAI 인수인계 문서

SentinelAI는 외부망 연결 없이 로컬 언어 모델(Ollama)과 검색 증강 생성(RAG)을 사용해 보안 정책 검토, 권한 신청 심사, 서버 설정 점검, 로그 감시를 수행하는 시스템입니다. AI는 위험 등급과 근거 조항만 제시하며, 승인, 반려, 조치 확정은 담당자가 직접 결정합니다.

---

## 1. 전체 아키텍처

### 시스템 구성

| 계층 | 구성 요소 | 역할 |
| --- | --- | --- |
| 수집 | 수집 노드, 보안 솔루션 로그, 기준 문서, 권한 DB | 서버 보안 설정, DLP 로그, 사내 보안 규정, 계정 및 권한 데이터를 모읍니다. |
| 처리 | FastAPI 웹 서버, SentinelAI 엔진, Ollama, Milvus(etcd 포함) | 기준 문서를 벡터 DB에 저장하고, 로컬 LLM으로 판정과 질의를 처리합니다. |
| 저장 | PostgreSQL (`main`, `results` 스키마) | 권한과 감사 기록(`main`) 및 AI 판정과 수집 기록(`results`)을 분리 저장합니다. |
| 출력 | React 웹 대시보드, Slack과 Teams 웹훅, SMTP 메일 | 조회와 결재 화면을 제공하고, 결재 대기와 위험 감지 시 알림을 보냅니다. |

### 작업 대기열과 AI 판정 흐름

모든 AI 판정 작업은 단일 워커가 우선순위 순서대로 하나씩 처리합니다.

1. 우선순위 0: 기준 문서 벡터 저장, 권한 신청 판정, 보유 권한 재검토
2. 우선순위 1: 빠른 로그 감시 (기본 5분 주기, 추론 단계를 꺼서 1차 판정)
3. 우선순위 2: 정밀 로그 감시 (기본 30분 주기, 전체 맥락으로 최종 판정), 서버 점검, 사용자 위협 예측, 정책 관리 검토, 종합 요약

개별 판정은 다음 순서로 동작합니다.

1. 배경 데이터 조회: 권한 DB, 로그, 수집 스냅샷, Milvus 규정 조항을 불러옵니다.
2. 1차 AI 판정: 불러온 데이터와 프롬프트를 Ollama 모델에 전달해 등급과 사유를 생성합니다.
3. 선례 대조: 비슷한 과거 사례의 운영자 결정과 비교하고, 어긋나면 1회 다시 판정합니다.
4. 근거 검증: 모델이 인용한 규정 조항이 실제 입력 문서에 있는지 코드로 확인합니다.
5. 결과 저장: 판정 결과와 검증 내역을 AI 결과 DB(`results`)에 저장합니다.

### 보안 설계 원칙

- 외부 API를 호출하지 않으며 내부망의 로컬 LLM만 사용합니다.
- 로그인, 결재, 로그 조회, 기준 문서 수정 등 주요 동작을 모두 감사 기록에 남깁니다.
- 일반 사용자(`user`), 보안 운영자(`manager`), 보안 총책임자(`top`, 루트 포함) 세 역할로 접근을 제한합니다.

---

## 2. 셋업 방법

### 사전 요구사항

- Docker Compose 또는 Podman
- Ollama 서버 및 모델 (`qwen3:14b`, `bge-m3`)

### 운영 서버 실행

```sh
cp .env.example .env
# .env 파일에서 Ollama 주소와 DB 비밀번호 등을 환경에 맞게 수정합니다.
docker compose up -d --build --wait
./sentinel create-root --login <아이디> --name <이름>
```

- 실행 후 `http://localhost:8000`으로 접속합니다.
- PostgreSQL(5432), Milvus(19530), etcd, 웹 서버(8000) 컨테이너가 함께 실행됩니다.
- 로그인 후 관리 메뉴의 기준 문서 화면에서 사내 보안 규정(`.md`, `.txt`, `.pdf`, `.xlsx`)을 올립니다.
- 종료 명령은 `docker compose down`입니다.

### 주요 환경 변수 (`.env`)

| 변수 | 설명 |
| --- | --- |
| `SENTINELAI_OLLAMA_BASE_URL` | Ollama 서버 주소 (같은 호스트면 `http://host.docker.internal:11434`) |
| `SENTINELAI_MODEL`, `SENTINELAI_QA_MODEL` | 판정 모델과 질의 응답 모델 이름 (기본 `qwen3:14b`) |
| `SENTINELAI_EMBEDDING_MODEL` | 기준 문서 임베딩 모델 이름 (기본 `bge-m3`) |
| `SENTINELAI_DB_PATH`, `SENTINELAI_RESULTS_DB_PATH` | 권한 DB와 AI 결과 DB의 PostgreSQL 접속 주소 |
| `SENTINELAI_MILVUS_URI` | Milvus 서버 주소 (컨테이너 실행 시 자동 연결) |
| `SENTINELAI_EVENTS_SOURCE` | DLP 로그 파일 또는 폴더 경로 (`.csv`, `.json`, `.jsonl`) |
| `SENTINELAI_FAST_INTERVAL_MIN`, `SENTINELAI_MONITOR_INTERVAL_MIN` | 빠른 감시와 정밀 감시 실행 간격(분) |
| `SENTINELAI_WEB_BIND` | 외부 접속 허용 시 `0.0.0.0` 설정 |
| `SENTINELAI_SLACK_WEBHOOK_URL`, `SENTINELAI_TEAMS_WEBHOOK_URL` | 운영자 채널 알림 웹훅 주소 (선택) |
| `SENTINELAI_SMTP_*` | 결재 결과 및 권한 회수 안내 메일 발송 설정 (선택) |

### 수집 노드 설치 (점검 대상 서버)

점검 대상 리눅스 서버에는 Python 3.8 이상, systemd, root 권한이 필요합니다.

1. 웹 화면의 정책 관리에서 노드를 등록하고 전용 키를 발급합니다.
2. 대상 서버에서 아래 명령으로 설치합니다.

```sh
sudo sh node/install.sh --server http://<SentinelAI주소>:8000 --key <노드키>
```

- 노드는 기본 30분마다 UFW, SSH, PAM, 계정, sudo 설정을 읽기 전용으로 수집해 전송합니다.
- 외부 통신이 막힌 서버는 `export` 명령으로 파일을 저장한 뒤, SentinelAI 서버에서 `./sentinel import-snapshots <폴더> --node <이름>`으로 반입합니다.

### 로컬 개발 및 테스트

```sh
# 1. Python 가상환경 준비
python3 -m venv .venv
.venv/bin/pip install -r requirements-dev.txt

# 2. 시험 환경 초기화 및 시험용 웹 실행 (8001 포트, sentinelai_dev DB 사용)
.venv/bin/python -m sentinelai.dev setup
.venv/bin/python -m sentinelai.dev web

# 3. 백엔드 테스트 실행
.venv/bin/python -m sentinelai.dev test
```

- 프론트엔드 개발은 `frontend/` 폴더에서 `npm ci`, `npm run dev`(5173 포트)로 진행합니다.
- 프론트엔드 수정 후 `npm run build`를 실행해 `sentinelai/web/static/`에 반영하고 함께 커밋합니다.
- 백엔드 응답 모델을 수정한 경우 `.venv/bin/python -m sentinelai.dev api-types`를 실행해 화면 타입 파일(`frontend/src/shared/api/schema.ts`)을 갱신합니다.

---

## 3. 소스 파트별 역할

| 경로 | 역할 |
| --- | --- |
| `sentinelai/engine/` | AI 판정 엔진 핵심부입니다. 모델과 DB 연결(`resource.py`), 작업 발행과 통계 집계(`issue.py`), 우선순위 작업 대기열(`queue.py`), 단일 워커 판정 실행(`worker.py`), 근거 조항 검증(`ground.py`), Milvus 벡터 저장과 검색(`rag.py`), 설정 로딩(`settings.py`), 외부 호출 인터페이스(`interface.py`)를 담당합니다. |
| `sentinelai/ask/` | 통합 AI 질의 에이전트입니다. 읽기 전용 조회 도구 6종(`tools.py`), 계획 수립부터 근거 선별과 답변 생성까지 5단계 처리(`agent.py`), 답변의 숫자와 조항 검증(`check.py`)을 담당합니다. |
| `sentinelai/sources/` | 데이터 조회 계층입니다. DLP 로그 파싱과 행동 신호 계산(`logs.py`), 서버 설정 스냅샷 분석(`snapshots.py`), 사용자 이력 통합(`people.py`), 운영자 결정 조회(`decisions.py`), 과거 선례 검색(`precedents.py`), 규정 검색(`regulations.py`), 보안 현황 집계(`overview.py`), 통합 진입점(`hub.py`)을 포함합니다. |
| `sentinelai/context/` | LLM 입력 텍스트 생성 계층입니다. 판정별 프롬프트(`prompts.py`), 입력 조합(`inputs.py`, `builders.py`, `person.py`, `precedent.py`), 모델 입력 한도에 맞춘 길이 조절(`budget.py`)을 담당합니다. |
| `sentinelai/db/` | PostgreSQL 접근 계층입니다. 연결 풀, 스키마 적용, 감사 기록(`core.py`, `*.sql`), 인증과 계정(`auth.py`), 권한 신청과 결재(`permissions.py`), 권한 목록(`catalog.py`), 운영자 결정(`decisions.py`), 기준 문서 원문(`regulations.py`), 노드 등록(`nodes.py`), 질의용 조회(`lookup.py`), AI 결과 저장(`results.py`), 알림용 변경 감지(`watch.py`)를 포함합니다. |
| `sentinelai/web/` | FastAPI 웹 서버입니다. 앱 실행과 공통 API(`main.py`), 인증과 권한 API(`api_permissions.py`), 노드 API(`api_nodes.py`), 기준 문서 API(`api_regulations.py`), PDF와 엑셀 텍스트 추출(`pdf_text.py`, `xlsx_text.py`), 응답 모델과 계약 검사(`responses.py`, `contract.py`), 화면용 결과 변환(`view.py`), Slack과 Teams 및 메일 알림(`notify.py`, `alert_cards.py`), 빌드된 정적 화면(`static/`)을 포함합니다. |
| `sentinelai/cli.py`, `dev.py` | 운영용 CLI(`create-root`, `index`, `monitor`, `import-snapshots`)와 로컬 개발 및 테스트 도구(`setup`, `web`, `test`, `targets`, `api-types`, `api-check`)를 제공합니다. |
| `frontend/src/` | React, TypeScript, Vite, Tailwind v4 기반 웹 화면입니다. 전체 틀과 세션 및 상태(`app/`), API 클라이언트와 자동 생성 타입 및 공용 UI(`shared/`), 메뉴별 화면(`features/`)으로 구성됩니다. |
| `node/` | 점검 대상 서버용 수집 데몬입니다. 보안 설정 수집(`collect.py`), 서버 전송과 실패 시 로컬 보관(`client.py`), 설치 스크립트(`install.sh`), 시험용 컨테이너 환경(`testenv/`)을 포함합니다. |
| `tests/` | pytest 기반 백엔드 자동화 테스트입니다. 권한 DB 트리거, API 응답 형식, 작업 대기열, 알림, 질의 검증 등을 검사합니다. |
| `data/` | 연습용 DLP 로그와 예시 기준 문서가 위치합니다. 컨테이너에는 읽기 전용으로 연결됩니다. |

---

## 4. 각 API 역할

모든 API는 `/api/auth/login`, `/api/nodes/snapshots`, `/internal/status`를 제외하고 로그인 세션 쿠키가 필요합니다. 최초 로그인 비밀번호를 변경하기 전에는 비밀번호 변경 외 API 호출이 차단됩니다.

### 인증

| 메서드 및 경로 | 접근 권한 | 역할 |
| --- | --- | --- |
| `POST /api/auth/login` | 전체 | 아이디와 비밀번호를 확인하고 HttpOnly 세션 쿠키를 발급합니다. |
| `POST /api/auth/logout` | 로그인 사용자 | 현재 세션을 종료하고 쿠키를 삭제합니다. |
| `GET /api/auth/me` | 로그인 사용자 | 로그인한 사용자의 계정과 역할 정보를 반환합니다. |
| `POST /api/auth/password` | 로그인 사용자 | 로그인한 사용자의 비밀번호를 변경합니다. |

### 계정과 권한 목록

| 메서드 및 경로 | 접근 권한 | 역할 |
| --- | --- | --- |
| `GET /api/users` | 보안 운영자, 보안 총책임자 | 전체 사용자 계정 목록을 조회합니다. |
| `POST /api/users` | 보안 운영자, 루트 | 새 사용자 계정을 생성합니다. |
| `PATCH /api/users/{user_id}` | 보안 운영자, 루트 | 계정 정보, 역할, 활성 상태, 직무, 퇴사일, 이메일을 수정합니다. 부서나 직무가 바뀌면 보유 권한 재검토 작업을 등록합니다. |
| `POST /api/users/{user_id}/reset-password` | 보안 운영자, 루트 | 대상 계정의 비밀번호를 초기화합니다. |
| `GET /api/access-catalog` | 로그인 사용자 | 신청 가능한 권한 목록을 조회합니다. 일반 사용자는 활성 항목만 받습니다. |
| `POST /api/access-catalog` | 보안 운영자, 보안 총책임자 | 새 권한 항목을 등록합니다. |
| `PATCH /api/access-catalog/{code}` | 보안 운영자, 보안 총책임자 | 권한 항목의 설명을 수정하거나 사용 여부를 전환합니다. |

### 권한 신청과 결재

| 메서드 및 경로 | 접근 권한 | 역할 |
| --- | --- | --- |
| `POST /api/requests` | 일반 사용자 | 권한 신청을 등록하고 AI 사전 판정 작업을 대기열에 넣습니다. |
| `GET /api/requests` | 로그인 사용자 | 권한 신청 목록을 조회합니다. 일반 사용자는 본인 신청만 받으며 AI 판정 정보는 제외됩니다. |
| `POST /api/requests/{request_no}/withdraw` | 신청자 본인 | 1차 결재 전 상태의 신청을 철회합니다. |
| `POST /api/requests/{request_no}/decision` | 보안 운영자, 보안 총책임자 | 1차 결재(운영자) 또는 최종 결재(총책임자)의 승인 및 반려를 처리합니다. |
| `POST /api/requests/{request_no}/revoke` | 보안 운영자, 보안 총책임자 | 승인된 유효 권한을 회수하고 신청자에게 안내 메일을 보냅니다. |
| `POST /api/requests/{request_no}/rejudge` | 보안 운영자, 보안 총책임자 | 권한 신청에 대한 AI 판정을 다시 요청합니다. |
| `GET /api/risk-people` | 보안 운영자, 보안 총책임자 | 최근 90일 내 부서나 직무 이동자 및 만료 후 미회수 권한 보유자를 조회합니다. |
| `GET /api/people` | 보안 운영자, 보안 총책임자 | 퇴사자, 이동자, 위험 권한 보유자 등 점검 대상 사용자 목록을 조회합니다. |

### 판정 결과, 운영자 결정, 현황 및 로그

| 메서드 및 경로 | 접근 권한 | 역할 |
| --- | --- | --- |
| `GET /api/results` | 보안 운영자, 보안 총책임자 | 최신 정책 검토, 서버 점검, 주의 이상 로그 감시 판정 결과와 운영자 결정 이력을 조회합니다. |
| `POST /api/decisions` | 보안 운영자, 보안 총책임자 | 정책 문제, 서버 점검, 로그 판정, 위협 예측 항목의 조치 결정 및 취소를 기록합니다. |
| `GET /api/overview` | 보안 운영자, 보안 총책임자 | 미조치 위험 건수, 조치 완료율, 일별 추이, 최근 조치 내역, AI 종합 요약을 조회합니다. |
| `GET /api/stats` | 보안 운영자, 보안 총책임자 | 기간별 로그 건수, 위협 판정 통계, 서버 점검 통계, 시스템 안전 점수를 조회합니다. |
| `GET /api/user-stats` | 보안 운영자, 보안 총책임자 | 사용자별 의심 점수, 행동 신호, 사용자 안전 점수, 권한 신청 통계를 조회합니다. |
| `GET /api/logs` | 보안 운영자, 보안 총책임자 | 기간, 사용자, 솔루션, 행위 조건으로 DLP 로그를 검색하고 집계합니다. 조회 내역은 감사 기록에 남습니다. |
| `GET /api/audit` | 보안 운영자, 보안 총책임자 | 특정 기준 문서, 계정, 권한 항목의 최근 감사 기록 20건을 조회합니다. |

### 기준 문서

| 메서드 및 경로 | 접근 권한 | 역할 |
| --- | --- | --- |
| `GET /api/regulations` | 보안 운영자, 보안 총책임자 | 권한 DB에 저장된 기준 문서 목록과 원문을 조회합니다. |
| `GET /api/regulations/index` | 보안 운영자, 보안 총책임자 | 기준 문서별 Milvus 벡터 조각 수를 조회합니다. |
| `POST /api/regulations` | 보안 운영자, 보안 총책임자 | 새 기준 문서를 저장하고 벡터 DB에 반영합니다. |
| `PUT /api/regulations/{name}` | 보안 운영자, 보안 총책임자 | 기존 기준 문서를 수정하고 해당 문서의 벡터 데이터를 갱신합니다. |
| `DELETE /api/regulations/{name}` | 보안 운영자, 보안 총책임자 | 기준 문서를 삭제하고 벡터 DB에서 해당 조각을 제거합니다. |
| `POST /api/regulations/extract` | 보안 운영자, 보안 총책임자 | 업로드한 PDF에서 텍스트만 추출해 반환합니다. 파일은 저장하지 않습니다. |
| `POST /api/regulations/extract-xlsx` | 보안 운영자, 보안 총책임자 | 업로드한 엑셀 파일에서 표 데이터를 추출해 반환합니다. 파일은 저장하지 않습니다. |

### 수집 노드

| 메서드 및 경로 | 접근 권한 | 역할 |
| --- | --- | --- |
| `POST /api/nodes/snapshots` | 노드 전용 Bearer 키 | 점검 대상 서버에서 수집한 보안 설정 원문을 받아 AI 결과 DB에 저장합니다. |
| `GET /api/nodes` | 보안 운영자, 보안 총책임자 | 등록된 노드 목록, 연결 상태, 마지막 점검 등급을 조회합니다. |
| `POST /api/nodes` | 보안 운영자, 보안 총책임자 | 새 수집 노드를 등록하고 전용 인증 키를 발급합니다. |
| `GET /api/nodes/{name}` | 보안 운영자, 보안 총책임자 | 특정 노드의 키, 최근 수집 이력, 직전 대비 변경 설정, 판정 기록을 조회합니다. |
| `PATCH /api/nodes/{name}` | 보안 운영자, 보안 총책임자 | 노드의 활성 또는 비활성 상태를 변경합니다. |
| `POST /api/nodes/{name}/key` | 보안 운영자, 보안 총책임자 | 노드 인증 키를 새로 발급하며 기존 키는 즉시 무효화합니다. |

### AI 질의, 작업 큐 및 시스템 상태

| 메서드 및 경로 | 접근 권한 | 역할 |
| --- | --- | --- |
| `POST /api/ask` | 보안 운영자, 보안 총책임자 | 기준 문서, 로그, 서버, 권한 DB를 도구로 조회해 자연어 질문에 답하고 근거를 반환합니다. |
| `GET /api/qa` | 보안 운영자, 보안 총책임자 | 본인의 질의 대화 목록 또는 특정 대화의 전체 질답 기록을 조회합니다. |
| `GET /api/jobs` | 보안 운영자, 보안 총책임자 | 실행 중이거나 대기 중인 작업, 진행률, 빠른 감시 주기 정보를 조회합니다. |
| `POST /api/jobs/{kind}` | 보안 운영자, 보안 총책임자 | 수동 판정 작업을 대기열에 등록합니다. (`policies`, `nodes`, `suspects`, `briefing`) |
| `POST /api/jobs/reset` | 보안 운영자, 보안 총책임자 | 현재 실행 중인 작업을 강제 중지하고 요청 시 같은 작업을 다시 등록합니다. |
| `GET /api/queue` | 보안 운영자, 보안 총책임자 | 우선순위별 대기열 상세 목록과 예약 작업 일정을 조회합니다. |
| `POST /api/queue/clear` | 보안 운영자, 보안 총책임자 | 대기열을 비우고 워커를 재시작한 뒤 미판정 작업을 다시 등록합니다. |
| `GET /api/health` | 보안 운영자, 보안 총책임자 | DB, Milvus, Ollama 모델과 임베딩 서버 연결 상태를 확인합니다. |
| `GET /internal/status` | 로컬 호스트(`127.0.0.1`) | 컨테이너 상태 점검용으로 작업 큐와 예약 상태를 반환합니다. |
