# 저장소 간 구조

여러 저장소가 각자 한 가지 책임을 맡는다. 이 문서는 그 경계, 새 일을 시작할 때 기존 자산을 찾는 순서, 일부러 받아들인 종속과 그것을 바꿀 때 고치는 곳을 적는다. 각 저장소 안의 구조는 그 저장소의 `AGENTS.md`와 `docs/architecture.md`가 기준이다.

이 저장소는 공개돼 있다. 여기에는 구조와 규칙만 적고 주소, 계정, 토큰, 실제 데이터는 적지 않는다.

기준 시점: 2026-12-15. automation-hub 골격 첫 커밋(1af8565), memories-bot 6b409a0, project-bot ab0a371, my-pi 7e62201.

## 저장소와 책임

| 저장소 | 맡는 것 | 맡지 않는 것 |
|---|---|---|
| memories | 지식 원본(노트) | 실행 코드 |
| my-pi | 스킬, 공통 지침, 평가 시나리오와 고정 데이터, 저장소 간 설계 문서 | 실행 권한 정책. 정책은 그것을 강제하는 코드가 있는 저장소에 둔다 |
| memories-bot | 위키 조회와 정리 PR. 메신저 멘션 → 큐 → 작업자 → 답글 | 위키와 관계없는 자동화 |
| project-bot | 개발 작업의 접수·상태·실행. 이슈 확인 → 실행기 → 보고 | 일정, 지식 조회, 알림 같은 다른 자동화 |
| automation-hub | 그 밖의 정기 작업·알림·집계, 공통 실행 경계(권한, 중복 방지, 모의 실행, 실행 기록), 다섯 계약의 기준 구현 | 독립 서버, 범용 모델 SDK, 워크플로 언어, 관리 화면 |

이름 주의: 지식 봇의 GitHub 저장소 이름은 `memories-bot`이고 Go 모듈 이름은 `memories-wiki-bot`이다. 문서에서 두 이름은 같은 저장소를 가리킨다.

## 관계

```text
memories (지식 원본)
  ├─ memories-bot이 API로 읽고, bot/ 브랜치에 PR을 연다 (머지는 사람)
  └─ my-pi 스킬이 로컬 복제본을 읽기만 한다

automation-hub ── 계약(도구·명세·실행 기록·모의 실행과 중복 방지·로그)의 기준
  ├─ memories-bot: import하지 않는다. 같은 항목 이름과 의미를 따른다
  └─ project-bot: import하지 않는다. 자체 포트(internal/runner/ports.go)를 쓴다

my-pi ── 평가 시나리오와 고정 데이터의 기준. 스킬 변경과 모델 변경에 같은 입력을 쓴다
```

- 저장소끼리 코드를 import하지 않는다. 두 봇과 허브의 공통 코드는 모두 `internal/` 아래에 있어 다른 모듈에서 import할 수 없다. 필요한 코드는 옮겨 오고 출처를 기록한다.
- 계약이 코드로 있는 곳에서는 타입이 기준이고 문서는 그 설명이다. 허브를 import하지 않는 저장소는 허브의 `docs/contracts/`에 적힌 항목 이름(JSON 키)과 의미를 그대로 쓴다.
- 계약을 바꾸면 이유와 영향받는 소비자를 바꾼 저장소의 `docs/decisions/`에 남긴다.

## 계약의 기준 위치

| 계약 | 기준 위치 | 다른 저장소의 소비자 |
|---|---|---|
| 도구 | automation-hub `internal/tool`, `docs/contracts/tool.md` | 없음(허브 내부) |
| 자동화 명세 | automation-hub `internal/manifest`, `docs/contracts/manifest.md` | 없음 |
| 실행 기록 | automation-hub `internal/record`, `docs/contracts/execution-record.md` | memories-bot 감사 기록 |
| 모의 실행과 중복 방지 | automation-hub `internal/run`, `docs/contracts/dry-run.md` | memories-bot 쓰기 경로 |
| 로그 | automation-hub `internal/redact`, `docs/contracts/logging.md` | memories-bot 로그 |
| 평가 시나리오 | my-pi `evaluations/` ([결정 0001](decisions/0001-evaluation-scenario-contract.md)) | 스킬·모델 비교 |
| 개발 실행 포트 | project-bot `internal/runner/ports.go` | 없음 |

## 기존 자산을 찾는 순서

새 일을 시작하기 전에 위에서부터 차례로 본다. 앞 단계에서 쓸 것을 찾으면 거기서 멈춘다.

1. **어느 저장소의 일인가.** 위키를 읽고 쓰면 memories-bot, 이슈에서 PR까지 가는 개발 작업이면 project-bot, 모델이 터미널에서 읽고 따라 하면 끝나는 절차면 my-pi의 스킬, 그 밖의 정기 작업·알림·집계면 automation-hub.
2. **이미 있는 자동화와 도구.** automation-hub `docs/catalog.md`(명세에서 생성된 목록)와 `internal/toolset`.
3. **기준 모양.** automation-hub `automations/example/`과 `docs/adding-automation.md`.
4. **이미 있는 스킬과 지침.** my-pi `skills/`, `instructions/`. 스킬끼리는 참조하지 않는다.
5. **기존 봇의 같은 기능.** project-bot의 포트와 작업 상태 전이(`internal/runner/ports.go`, `internal/job`), memories-bot의 위키 읽기·쓰기와 모델 호출(`internal/wiki`, `internal/wikiwrite`, `internal/llm`). import할 수 없으므로 실제로 중복될 때만 옮기고 출처를 적는다.
6. **보류 목록.** automation-hub `docs/deferred.md`. 여기 있는 것은 "다시 볼 조건"이 실제로 생기기 전에는 만들지 않는다.
7. 위에 없으면 새로 만든다. 공통 코드는 특정 자동화의 필요가 있을 때만 고친다.

## 수용한 종속과 교체 시 고치는 곳

받아들인 종속은 경계 뒤에 둔다. 아래 "고치는 곳"은 기준 커밋의 코드를 읽어 정리한 것이다. 실제로 교체하면 바꾼 파일과 남은 결합을 이 표와 해당 저장소의 결정 기록에 덧붙인다.

### AWS (실행 환경, 큐, 상태 저장, 비밀 저장)

| 저장소 | 고치는 곳 |
|---|---|
| automation-hub | `run.Claims`, `record.Sink`의 운영용 구현과 배포 설정(아직 없음, 예약 실행 작업에서 추가). 자동화 코드와 계약 패키지는 AWS를 import하지 않는다 |
| memories-bot | `cmd/bot/main.go`(Lambda 진입점), `internal/queue`, `internal/awssig`, `internal/config`, `serverless.yml`, `build.sh`, `deploy.sh` |
| project-bot | `internal/store/dynamo`, `internal/queue/sqs`, `internal/ssm`, `cmd/receiver`, `serverless.yml`. 실행기와 접수 로직은 포트 뒤에 있어 영향이 없다 |

### 모델

| 저장소 | 고치는 곳 |
|---|---|
| automation-hub | 모델을 부르는 도구의 구현(아직 없음). 자동화는 모델 없이도 기본 결과를 낸다 |
| memories-bot | `internal/llm`, `internal/brain`의 도구 호출 루프. 모델이 실패하면 키워드 검색으로 답한다 |
| project-bot | `internal/claude`(실행 도구 호출과 자식 환경 허용 목록) |
| my-pi | 스킬은 표준 형식이라 고칠 곳이 없다. 같은 평가 시나리오로 다시 잰다 |

### 런타임 (터미널 에이전트, 실행기)

| 저장소 | 고치는 곳 |
|---|---|
| my-pi | `extensions/`(Pi 전용 기능만 둔다. 아직 없음). `skills/`는 다른 런타임에서도 그대로 읽힌다 |
| project-bot | `internal/claude`. 남은 결합: 실행 포트의 인터페이스 이름에 도구 이름이 들어 있다(`ClaudeCLI`). 공급자 이름 없는 포트는 개발 실행 포트 작업의 범위다 |
| automation-hub | 해당 없음. 자동화는 컴파일되어 들어가고 자체 런타임을 만들지 않는다 |

### 메신저

| 저장소 | 고치는 곳 |
|---|---|
| automation-hub | `notification.send` 도구의 구현 하나 |
| memories-bot | `internal/slackevents`, `internal/slackclient`, `cmd/bot/main.go`의 이벤트 분기 |
| project-bot | `internal/slack`, `internal/receiver`의 응답 처리. 명령 해석(`internal/command`)은 텍스트만 본다 |

## 회사와 개인

배포, 계정, 토큰, 큐, 로그, 작업 공간을 나눈다. 허브의 명세 `environment`와 실행 환경이 다르면 실행 경계가 막는다. 회사 자료와 기기는 허용 범위를 확인하기 전에는 쓰지 않는다.
