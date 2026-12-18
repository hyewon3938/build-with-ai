---
description: 프로젝트 초기 세팅 - 인터뷰부터 컨벤션·문서 체계·GitHub·워크플로우 연결까지
disable-model-invocation: true
---

# /init-project - 프로젝트 초기 세팅

새 프로젝트의 컨벤션, 문서 체계, GitHub 설정을 한 번에 만든다. 끝나면 `/design`으로 첫 기능을 기획할 수 있는 상태가 된다.

## 입력

$ARGUMENTS

받은 내용을 인터뷰의 출발점으로 쓴다. 비어 있으면 어떤 프로젝트를 만들려는지부터 묻는다.

## 멈추는 지점

단계마다 확인받는 대신 아래 3곳에서만 멈춘다. 나머지 로컬 파일은 승인받은 계획대로 만든다.

1. 인터뷰 요약: 인터뷰를 마치면 정리한 내용을 확인받는다.
2. 생성 계획: 만들 파일 목록과 원격 작업 목록을 한 번에 보여 주고 승인받는다.
3. 원격 작업 직전: `git push`, `gh repo edit`, `gh label create`, `gh issue create`처럼 원격 상태를 바꾸는 명령은 실행 직전에 하나씩 확인받는다.

## 실행 흐름

### 1. 인터뷰

- 한 번에 2\~3개씩 묻는다. 선택지가 뚜렷하면 AskUserQuestion을 쓰고, 옵션 라벨은 아라비아 숫자나 알파벳으로 단다.
- 묻는 항목은 목적과 도메인, 기술 스택, 규모와 함께 일하는 사람 수, 배포 방식과 인프라, 보안이나 성능 같은 특수 요구, repo 공개 여부다.
- 배포 방식은 base 브랜치에 머지하면 자동으로 배포되는지, 사람이 명령으로 올리는지까지 묻는다. 7단계 CLAUDE.md와 8단계 LOCAL 파일이 이 답에 따라 달라진다.
- 정보가 모이면 요약해서 확인받는다. 사용자가 그만 묻자고 하면 바로 요약으로 넘어간다.

### 2. 프로젝트 분석

- 기술 스택을 고른 근거와 선택마다의 장단점, 예상되는 리스크를 정리한다.
- 지금 필요한 것과 나중에 붙여도 되는 것을 나눠 적는다.

### 3. 문서 세트 결정

프로젝트 성격에 맞춰 지금 필요한 문서만 고른다.

| 프로젝트 성격 | 문서 세트 |
|------|------|
| 몇 주 안에 끝나는 실험 | `CLAUDE.md`, `docs/conventions.md` |
| 기능이 계속 쌓이는 프로젝트 | 위 2개에 `docs/README.md`, `docs/design-notebook/`, `docs/adr/`, LOCAL 파일 |
| 하위 도메인이 뚜렷한 프로젝트 | 위에 `docs/domains/<domain>.md` |

`/build`는 없는 문서를 만나면 그 단계를 건너뛰고, `/design`은 설계 문서를 둘 곳이 없을 때만 어디에 둘지 묻는다. 최소 세트로 시작해도 흐름은 그대로 돌고, 나중에 문서를 만들면 그때부터 채워진다.

정한 뒤 만들 파일 목록과 원격 작업 목록을 보여 주고 승인받는다.

### 4. 코드 컨벤션

`docs/conventions.md`를 프로젝트 성격과 규모에 맞게 만든다. 절마다 그 규칙을 두는 이유를 한 줄씩 적는다.

- 잘 바뀌지 않는 원칙: 네이밍, Conventional Commits 기반 커밋 메시지, env와 API 키 관리 같은 보안 규칙, 테스트 원칙, 가독성 원칙
- 진행하면서 바뀔 수 있는 규칙: 디렉터리 구조, 추상화 기준, import 정렬, 에러 처리 패턴, 프로젝트 고유 패턴
- 리팩토링 기준: 중복 횟수나 함수 길이 같은 시작 조건, 우선순위, 지금 할 일과 미룰 일을 나누는 기준
- 보안 체크리스트: `/review-code`와 `/build`의 리뷰 단계가 이 절을 기준으로 삼는다. 크리덴셜, 입력 검증, 인증, 로그에 남는 값을 프로젝트에 맞게 적는다.

### 5. 브랜치 전략

- 브랜치 이름은 `feature/`, `fix/`, `refactor/`처럼 종류를 앞에 붙이고, 이슈 1개에 PR 1개를 기본으로 한다. `/build`가 세션 하나를 이슈 1개, 브랜치 1개, PR 1개로 끝내기 때문이다.
- base 브랜치를 하나로 할지 main과 dev로 나눌지는 프로젝트에 맞춰 고르고 근거를 적는다.
- base 브랜치와 GitHub 기본 브랜치를 맞춘다. 둘이 다르면 `gh pr create`가 다른 브랜치를 PR base로 잡는다. 원격 작업이라 실행 직전에 확인받는다.

```bash
git branch -M main
git push -u origin main
gh repo edit --default-branch main
```

### 6. 이슈 라벨

- feat, bug, refactor, docs, chore처럼 프로젝트에 맞는 라벨과 색을 정한다.
- `gh label create`로 만든다. 원격 작업이라 실행 직전에 확인받는다.
- 라벨을 언제 쓰는지는 `docs/conventions.md`에 적는다.

### 7. CLAUDE.md

프로젝트 루트에 만든다. 세션마다 통째로 맥락에 들어가는 파일이라 규칙과 문서 위치만 적고, 상세는 `docs/`로 보낸다. 작업 기록과 진행 상태는 적지 않는다. `guard-doc-size` 훅이 20,000자를 넘는 `CLAUDE.md`의 커밋을 막는다.

- 프로젝트 개요: 아키텍처, 기술 스택, 디렉터리 구조
- 개발 규칙 요약: 핵심만 적고 상세는 `docs/conventions.md`를 가리킨다.
- 작업 방식: 기획은 `/design`, 구현은 `/next`나 `/build <세션 이름>`으로 한다는 것, 세션은 이슈 1개와 브랜치 1개와 PR 1개로 끝내고 세션마다 worktree에서 진행한다는 것, LOCAL 파일은 메인 체크아웃 루트에 두고 worktree에서도 그 경로의 파일을 고친다는 것을 적는다.
- 배포: 머지하면 자동으로 배포되는 프로젝트는 `/deploy`를 쓰지 않는다고 적고, 사람이 올리는 프로젝트는 `/deploy`로 올린다고 적는다. `/build` 마무리가 이 문장을 보고 배포 대기 표를 쓸지 정한다.
- 문서 구조: 8단계 표에서 이 프로젝트가 만든 문서만 옮긴다.
- Claude 작업 규칙: 세션 범위 밖의 일은 같은 브랜치에 넣지 말고 이슈로 나눠 다른 세션에서 한다.
- 보안 규칙: 민감 정보를 코드와 커밋에 넣지 않는다. public repo면 커밋 메시지, 이슈, PR을 누구나 읽는 공개 문서로 쓰고 개인 상황, 재정, 인프라 정보를 적지 않는다는 규칙을 반드시 넣는다.

### 8. 문서 체계

3단계에서 정한 문서를 골격까지 만든다. `/design`, `/next`, `/build`, `/deploy`, `/track`이 이 구조를 전제로 동작한다.

| 문서 | 역할 | 고치는 스킬 |
|------|------|-------|
| `docs/README.md` | 문서 종류와 폴더 안내 | 폴더가 늘 때 `/build` |
| `docs/design-notebook/` | 큰 기능의 설계 과정 | `/design`, `/build` |
| `docs/adr/` | 되돌리기 어려운 결정 | `/build`가 쓰고 대상 판단은 `/design` |
| `docs/domains/<domain>.md` | 도메인별 스키마, API, 로직 | `/design`이 골격, `/build`가 본문 |
| `LOCAL-SESSIONS.md` | 세션 대기열과 배포 대기 표 | `/design`이 행 추가, `/build`가 상태 갱신, `/deploy`가 배포한 행 삭제 |
| `LOCAL-TRACK.md` | 배포 뒤 확인 목록 | `/build`가 묶음 생성, `/deploy`가 배포 시각 기입, `/track`이 확인 |
| `LOCAL-CONTEXT.md` | 커밋하지 않는 프로젝트 맥락과 배포 절 | 사용자가 채우고 `/design`, `/build`, `/deploy`가 읽음 |
| `LOCAL-HISTORY.md` | 배포 기록 | `/deploy` |

만드는 것은 아래와 같다.

- `docs/README.md`: 문서를 현황 문서와 기록 문서로 나눈 표를 넣는다. 현황 문서는 코드가 바뀔 때 함께 고치고, 기록 문서는 쓴 뒤 고치지 않는다. domains와 conventions는 현황이고 adr과 design-notebook은 기록이다. 지금 상태는 현황 문서와 코드를 근거로 판단한다는 문장을 함께 적는다.
- `docs/adr/`: `README.md`에 인덱스와 Michael Nygard 포맷 설명을 넣고 `template.md`를 만든다. 2단계에서 정리한 판단 가운데 `<이 스킬 폴더>/../design/references/adr-criteria.md`의 기준에 2개 이상 해당하는 것은 `0001-<제목>.md`로 쓴다.
- `docs/design-notebook/`: 폴더와 `README.md`를 만들고, 큰 기능 하나에 파일 하나를 두고 단계마다 절을 이어 쓴다고 적는다.
- `docs/domains/`: 하위 도메인이 있으면 도메인 문서 템플릿 1개를 만든다.
- `docs/_personal/`: public repo면 `.gitignore`에 등록한다. 공개하면 안 되는 개인 맥락은 여기에만 적는다.
- `.gitignore`에 `LOCAL-*.md`를 넣는다. `LOCAL-SESSIONS.md`는 첫 `/design`이, `LOCAL-TRACK.md`는 첫 `/build` 마무리가 만든다. 대기열 모양은 `<이 스킬 폴더>/../design/references/queue.md`에, 확인 묶음 모양은 `<이 스킬 폴더>/../build/references/wrap-up.md`의 「배포 뒤 확인 묶음」에 있다.
- `LOCAL-CONTEXT.md`: 사람이 올리는 프로젝트면 배포 절의 제목과 서버 접속, 백업, 올리기, 빌드와 재시작, 상태 확인 항목만 만들어 두고 값은 사용자가 채우게 한다. `/deploy`는 이 절이 없으면 멈춘다.
- `.worktreeinclude`: `.env`처럼 worktree에서도 필요한 gitignored 설정 파일이 있으면 그 이름을 적는다. `/build`가 worktree를 만들 때 여기 적힌 파일이 복사된다.

ADR에는 판단의 근거와 포기한 대안을 적는다. 무엇이 언제 바뀌었는지는 PR 본문에 남기고, 기능 목록과 연표 문서는 따로 만들지 않는다. 지금 있는 기능은 도메인 문서와 코드에서 찾는다.

### 9. Docker 설정

컨테이너로 돌리는 프로젝트면 `Dockerfile`, `docker-compose.yml`, `.dockerignore`를 스택에 맞게 만든다.

### 10. 스킬 확인

스킬은 사용자 레벨 `~/.claude/skills/`에 있어서 프로젝트마다 만들지 않는다. 원본은 `build-with-ai` repo의 `plugin/skills/`이고 `~/.claude/skills/`는 그 심링크라서, 스킬을 고칠 때는 repo에서 고치고 커밋한다. 여기서는 아래 스킬이 보이는지만 확인하고, 안 보이면 `~/.claude/skills/` 폴더와 심링크를 확인하라고 안내한다.

| 스킬 | 하는 일 |
|------|------|
| `/design` | 인터뷰, 설계 문서, 이슈, 대기열 행 |
| `/next` | 대기열 맨 앞 세션의 시작 전 확인 뒤 `/build` |
| `/build` | worktree, 구현, 리뷰, PR, 머지 뒤 마무리 |
| `/deploy` | LOCAL 파일의 배포 절대로 운영에 올리기 |
| `/track` | 배포 뒤 확인 목록 처리 |
| `/slack-feedback` | 슬랙 피드백을 원인별 세션으로 묶기 |
| `/review-code` | 브랜치 diff의 보안, 품질, 컨벤션 리뷰 |
| `/orchestrate` | 넓은 탐색과 감사를 서브에이전트로 나눠 진행 |
| `/writing` | 한국어 산문 문체 |

```
/init-project (1회) → /design → LOCAL-SESSIONS.md 대기열 → (새 세션) /next 또는 /build <세션> → PR → 머지 뒤 마무리 → /deploy → /track
```

### 11. 초기 이슈

- 설계에서 나온 기능 목록을 GitHub 이슈로 등록한다. 원격 작업이라 실행 직전에 확인받는다.
- 6단계 라벨을 달고, 우선순위에 따라 마일스톤을 정한다.
- 이슈 본문은 공개 문서라서 기능과 기술 관점으로만 쓰고 개인 상황과 민감 정보를 적지 않는다.
- 이 이슈들은 할 일 목록이다. 구현할 차례가 된 이슈는 `/design`에 넘겨 세션으로 나누고 대기열에 넣은 뒤 시작한다.

### 12. 최종 확인

만든 파일 목록과 파일마다의 역할을 요약하고, 이어서 쓸 흐름을 안내한다.

```
기능 개발: /design → (새 세션) /next → /deploy → /track
작은 수정: /design이 이슈 하나와 대기열 행 하나만 만들고, 구현은 /build
리뷰만: /review-code
넓은 탐색과 감사: /orchestrate
```

## 주의사항

- 기술 선택과 규칙마다 근거를 함께 적는다.
- 지금 규모에 맞는 수준으로 만들고, 나중에 넓힐 자리는 어디인지 적어 둔다.
- `.env`와 credentials 같은 민감 정보는 어떤 파일에도 값을 적지 않는다.
- public repo면 이슈, 커밋, PR을 누구나 읽는 공개 문서로 쓴다.
