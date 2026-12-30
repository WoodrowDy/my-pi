# AGENTS.md

이 저장소에서 작업하는 에이전트와 사람이 먼저 읽는 문서다.

## 이 저장소가 하는 일

어떤 AI에서든 가져다 쓸 개인 스킬, 에이전트 지침, 평가 기준을 관리한다. Pi 패키지로 설치해 여러 PC에서 같은 스킬을 쓴다.

```bash
pi install git:https://github.com/WoodrowDy/my-pi
```

맡지 않는 것: 저장소 간 역할과 진행 순서(automation-hub), 자동화 코드와 실행 권한 정책(그것을 실행하는 저장소), 지식 원본(memories).

## 구조

| 경로 | 내용 |
|---|---|
| `skills/<이름>/SKILL.md` | 스킬 하나. Agent Skills 표준 형식 |
| `instructions/` | 모든 작업에 공통으로 적용하는 지침 |
| `evaluations/fixtures/` | 평가용 고정 데이터. 전부 합성한 것 |
| `evaluations/scenarios/` | 평가 시나리오. 스킬 변경과 모델 변경에 같은 입력을 쓴다 |
| `docs/decisions/` | 스킬, 지침, 평가에 대한 결정과 이유 |

`skills/` 밖의 디렉터리는 필요한 작업에서 처음 만든다.

`skills/`는 Pi 전용이 아니다. 다른 런타임에서도 그대로 읽을 수 있게 표준 형식만 쓴다. Pi에서만 동작하는 것은 `extensions/`에 둔다.

## 규칙

- 이 저장소는 공개돼 있다. 토큰, 개인 기록, 회사 자료, 내부 주소를 넣지 않는다. 평가 데이터에 실제 노트나 실제 일정을 복사하지 않는다.
- 스킬의 `description`은 "무엇을 하는가"와 "언제 쓰는가"를 함께 적는다. 다른 스킬과 겹치는 표현이 있으면 경계를 분명히 한다.
- 스킬끼리 서로 참조하지 않는다. 공통 내용은 `instructions/`로 올리거나 스킬의 `references/`에 둔다.
- 스킬을 고치면 해당 시나리오를 함께 고치고, 선택·출력·오선택 방지 세 가지를 확인한다.
- 실행 권한을 정하는 정책은 여기에 두지 않는다. 정책은 그것을 강제하는 코드가 있는 저장소에 둔다.
- 스킬, 지침, 평가 기준을 바꾸는 결정은 `docs/decisions/`에 이유를 남긴다. 둘 이상의 저장소가 따라야 하는 결정은 여기가 아니라 automation-hub의 `docs/decisions/`에 둔다.

## 고치는 곳

| 하려는 일 | 고치는 곳 |
|---|---|
| 새 스킬 | `skills/<이름>/SKILL.md`, `README.md`의 스킬 표, `evaluations/scenarios/` |
| 공통 지침 변경 | `instructions/` |
| 평가 시나리오 추가 | `evaluations/scenarios/`와 필요한 `evaluations/fixtures/` |
| 저장소 간 책임 변경 | automation-hub의 `docs/repositories.md`, `docs/decisions/` |

## 관련 저장소

| 저장소 | 책임 |
|---|---|
| memories | 지식 원본 |
| memories-wiki-bot | 위키 조회와 정리 PR |
| project-bot | 개발 작업의 접수·상태·실행 |
| automation-hub | 그 밖의 자동화와 공통 실행 경계, 도구·명세·실행 기록 계약 |
