# ai-skills

Claude Code용 스킬을 모아 관리하는 저장소입니다. 저장소 전체가 하나의 플러그인(`ai-skills`)이라, 한 번 설치하면 모든 프로젝트와 클라우드 세션에서 같은 스킬을 씁니다. 스킬은 `skills/` 폴더에 있고, 설치 방법은 아래 [사용법](#사용법)에 있습니다.

## 자동 업데이트

직접 만든 brand-style-slides를 뺀 모든 스킬과 `AGENTS.md`는 GitHub Actions가 매주 월요일 원본을 확인합니다. 바뀐 내용이 있으면 main에 바로 넣지 않고 PR을 엽니다. find-skills는 `auto/sync-find-skills`, 나머지는 `auto/sync-other-skills` 브랜치에서 PR이 열리고, 합치기 전까지는 새 PR 대신 같은 PR이 최신 원본으로 갱신됩니다. 스킬은 Claude가 따르는 지시문이고 실행되는 스크립트도 들어 있으므로, PR 본문의 확인 항목을 보고 합치세요.

예약 시각은 한국 시간 월요일 09:23(find-skills)과 10:17(나머지)이지만, GitHub의 예약 실행은 몇 시간 늦거나 건너뛸 때가 있습니다. 바로 확인하려면 Actions 탭에서 워크플로를 고르고 Run workflow를 누르세요. 실행 내역도 Actions 탭에서 볼 수 있습니다.

Actions가 PR을 열려면 저장소 Settings → Actions → General → Workflow permissions에서 "Allow GitHub Actions to create and approve pull requests"를 켜 두어야 합니다. 꺼져 있으면 실행이 실패합니다.

원본 한 곳의 폴더 경로만 바뀌어도 그 워크플로 전체가 실패해 그 주의 업데이트가 반영되지 않습니다. 실패 알림을 받으면 Actions 기록에서 실패한 경로를 확인하고, 원본 저장소에서 새 위치를 찾아 `.github/workflows/`의 경로를 고치세요.

frontend-design의 좁힌 호출 설명과, Superpowers 본문에서 `superpowers:` 접두어를 지운 것은 업데이트 후에도 유지합니다. brand-style-slides의 디자인 자료는 실행 시 원본에서 가져옵니다. 자동 업데이트 대상 폴더를 직접 수정하면 다음 업데이트 PR에서 원본대로 되돌려지므로, 바꿀 내용은 워크플로에 넣으세요.

main에 합친 변경은 설치된 플러그인이 업데이트되어야 반영됩니다. 업데이트 방법은 [사용법](#사용법)에 있습니다. 아래 기능 설명은 작성 시점의 안내이므로 상세 사용법은 각 스킬의 SKILL.md를 확인하세요.

## 포함된 스킬

| 스킬 | 출처 | 라이선스 |
|---|---|---|
| `frontend-design` | [anthropics/skills](https://github.com/anthropics/skills) | Apache License 2.0 |
| Superpowers 스킬 15개 (아래 표) | [obra/superpowers](https://github.com/obra/superpowers) (자동 업데이트) | MIT |
| `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) (자동 업데이트) | Apache License 2.0 |
| `find-skills` | [vercel-labs/skills](https://github.com/vercel-labs/skills) ([skills.sh](https://www.skills.sh/vercel-labs/skills/find-skills)) | MIT |
| `grilling`, `grill-me`, `grill-with-docs`, `improve-codebase-architecture`, `handoff`, `domain-modeling`, `codebase-design` | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| `ffmpeg-skill` | [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) (자동 업데이트) | MIT |
| `brand-style-slides` | 직접 작성 (디자인 데이터: [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)) | MIT (디자인 데이터) |
| `AGENTS.md` (Karpathy 가이드라인) | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (자동 업데이트) | MIT |

### AGENTS.md (Karpathy 가이드라인)

코딩 에이전트가 흔히 저지르는 실수를 줄이는 행동 지침입니다. Andrej Karpathy의 관찰을 바탕으로 정리된 네 가지 원칙으로 되어 있습니다.

| 원칙 | 내용 |
|---|---|
| Think Before Coding | 가정을 드러내 말하고, 해석이 여러 가지면 고르지 말고 묻기 |
| Simplicity First | 요청받은 것만 최소한의 코드로. 쓰이지 않을 추상화·설정·예외 처리 금지 |
| Surgical Changes | 필요한 줄만 고치기. 관련 없는 리팩터링·포맷 변경 금지 |
| Goal-Driven Execution | 작업을 검증 가능한 목표(테스트 등)로 바꾸고 확인될 때까지 반복 |

`AGENTS.md`는 Codex, Cursor, Copilot, Gemini CLI 등 여러 에이전트가 함께 읽는 공용 형식입니다. Claude Code는 `CLAUDE.md`를 읽으므로, `CLAUDE.md`에는 `@AGENTS.md` 한 줄만 두어 같은 내용을 불러오게 했습니다. 내용은 `AGENTS.md` 한 곳에서만 고치면 됩니다.

다른 프로젝트에서 쓰려면 두 파일을 프로젝트 루트에 복사합니다. 프로젝트에 이미 `AGENTS.md`가 있으면 내용을 그 파일에 합치세요.

```bash
cp AGENTS.md CLAUDE.md /path/to/project/
```

본문은 원본 `CLAUDE.md`와 같고, 제목과 맨 아래 출처 주석만 다릅니다. 자동 업데이트 워크플로가 매주 원본 `CLAUDE.md`를 받아 제목만 `AGENTS.md`로 바꿔 PR로 올리므로, `AGENTS.md`를 직접 고치면 다음 업데이트 PR에서 되돌려집니다. 프로젝트별 지침은 이 파일 대신 복사해 간 프로젝트의 `AGENTS.md`에 더하세요. `CLAUDE.md`는 자동 업데이트 대상이 아닙니다.

### frontend-design

새 UI를 만들거나 기존 UI를 다시 디자인할 때, 템플릿 같은 결과 대신 주제에 맞는 뚜렷한 디자인을 만들도록 Claude를 안내합니다. 방향 잡기, 서체·색·레이아웃·모션 선택, 흔한 AI 디자인 패턴 피하기, 계획 → 구현 → 자체 점검 순서, UI 문구 작성 원칙을 다룹니다.

원본 설명(description)은 "새 UI를 만들거나 기존 UI를 다시 디자인할 때" 불리도록 되어 있습니다. 이 저장소에서는 impeccable과 겹치지 않도록 새 UI를 처음 만들 때로 좁히고, 기존 화면 작업은 impeccable을 쓰라는 문장을 덧붙였습니다. 본문은 원본 그대로입니다.

### find-skills

"X는 어떻게 해?", "X용 스킬 있어?"처럼 묻거나 Claude가 할 수 있는 일을 넓히고 싶을 때, 공개 에이전트 스킬 생태계에서 맞는 스킬을 찾아 설치하도록 돕습니다. [skills.sh](https://skills.sh/) 순위표를 먼저 보고, `npx skills find <검색어>`로 찾은 뒤, 설치 수·출처·GitHub 스타로 품질을 확인하고 나서 `npx skills add <owner/repo@skill>` 설치 명령을 제안합니다. 맞는 스킬이 없으면 직접 돕거나 `npx skills init`으로 새 스킬을 만들도록 안내합니다.

Node.js(`npx`)가 필요하며, 검색과 설치 시 skills.sh와 GitHub에 접속합니다.

```
PDF 다루는 스킬 있는지 찾아줘.
```

### grilling / grill-me

계획·설계·결정을 끝까지 파고드는 인터뷰 스킬입니다. 결정 사항을 가지가 있는 트리로 보고, 먼저 물을 수 있는 질문을 한 라운드에 번호를 붙여 묻습니다. 질문마다 권장 답을 붙이므로 "네"라고만 해도 수락됩니다. 확인 가능한 사실은 사용자에게 묻지 않고 서브에이전트가 찾습니다. 모든 가지를 확인하고 사용자가 공통 이해에 도달했다고 확인하면 끝납니다.

| 스킬 | 역할 |
|---|---|
| `grilling` | 인터뷰 본체. "grill" 같은 표현이나 계획을 검증하고 싶다는 요청에 모델이 자동으로 부를 수 있음 |
| `grill-me` | `grilling`을 부르는 얇은 래퍼. 모델이 자동으로 부르지 않고 `/ai-skills:grill-me`로 직접 호출할 때만 동작 |

`grill-me`가 `grilling`을 호출하므로 두 폴더를 함께 두어야 합니다. 본문은 원본 그대로입니다.

```
/ai-skills:grill-me 이번 결제 모듈 리팩터링 계획
```

### grill-with-docs / improve-codebase-architecture / handoff

mattpocock/skills에서 Superpowers와 겹치지 않는 것만 골라 넣었습니다. Superpowers에 이미 있는 구상·계획·TDD·디버깅·코드 리뷰 역할의 스킬(`tdd`, `diagnosing-bugs`, `code-review`, `to-spec` 등)은 넣지 않았습니다. 같은 일을 하는 스킬이 두 개 있으면 어느 쪽이 불릴지 예측하기 어렵기 때문입니다.

| 스킬 | 하는 일 | 호출 |
|---|---|---|
| `grill-with-docs` | `grilling`처럼 계획을 캐물으면서, 확정된 용어는 `GLOSSARY.md`에, 되돌리기 어려운 결정은 `docs/adr/`에 바로 기록 | `/ai-skills:grill-with-docs`로만 |
| `improve-codebase-architecture` | 최근 자주 바뀐 곳을 중심으로 구조를 살펴, 얕은 모듈을 깊게 만들 후보를 HTML 보고서로 보여 줌. 고른 후보는 질문을 주고받으며 다듬음 | `/ai-skills:improve-codebase-architecture`로만 |
| `handoff` | 지금 대화를 새 세션이 이어받을 수 있는 인계 문서로 정리 | `/ai-skills:handoff`로만 |
| `domain-modeling` | 용어집과 ADR을 쓰는 규칙. 위 두 스킬이 불러 씀 | 자동 |
| `codebase-design` | 깊은 모듈 설계 용어(module, interface, seam, adapter 등)와 원칙. `improve-codebase-architecture`가 불러 씀 | 자동 |

"`/…`로만"이라고 적은 세 스킬은 원본에 `disable-model-invocation: true`가 있어 Claude가 알아서 부르지 않습니다. 보고서와 인계 문서는 저장소가 아니라 OS 임시 폴더(`$TMPDIR`, 없으면 `/tmp`)에 저장됩니다. 웹이나 앱에서 쓰는 클라우드 세션에서는 이 폴더를 앱에서 열 수 없고 세션이 끝나면 지워지므로, `/ai-skills:handoff 인계 문서 내용을 대화창에 그대로 보여줘`처럼 결과를 대화창에 보여 달라고 덧붙이세요.

`domain-modeling`과 `codebase-design`은 위 스킬이 부르지 않아도, 용어 정리·ADR·모듈 인터페이스 설계 이야기가 나오면 Claude가 따로 부를 수 있습니다. 이때 `domain-modeling`은 프로젝트에 `GLOSSARY.md`나 `docs/adr/`를 만들 수 있습니다.

`grill-with-docs`와 `improve-codebase-architecture`는 둘 다 `grilling`과 `domain-modeling`을 부르고, `improve-codebase-architecture`는 `codebase-design`도 부릅니다. 다른 프로젝트로 복사할 때 이 스킬들을 함께 복사하세요. 본문은 원본 그대로입니다.

```
/ai-skills:grill-with-docs 주문 취소 기능 설계
/ai-skills:improve-codebase-architecture 결제 모듈
/ai-skills:handoff 다음 세션은 테스트 작성부터
```

### ffmpeg-skill

내 컴퓨터의 FFmpeg로 영상·오디오를 편집하는 스킬입니다. 자르기·이어 붙이기·화면비 맞추기·속도 조절·자막·오버레이·무음 구간 제거·싱크 맞추기·음량(LUFS) 맞추기·HDR→SDR·플랫폼별 내보내기와 검사까지 42개 Python 스크립트(`scripts/`)로 처리합니다. mp4·mov·wav 같은 파일이나 자막, 릴스·쇼츠, 유튜브·틱톡 업로드, ffmpeg를 언급하면 불립니다. 먼저 `probe.py`로 파일을 확인하고, 작업 후 결과를 검사하는 순서로 진행합니다.

FFmpeg 6.1 이상과 Python 3.10 이상이 필요합니다. 표준 라이브러리만 쓰고, 클라우드나 API 키는 필요 없습니다. 플랫폼 프리셋은 `templates/`(유튜브, 쇼츠, 릴스, 틱톡 등)에 있습니다.

```
interview.mp4에서 무음 구간 빼고 쇼츠용 세로 영상으로 만들어줘.
```

#### 원본과 다른 점

- 원본의 `npx ffmpeg-skill` 설치기가 복사하는 파일(`SKILL.md`, `scripts/`, `templates/`, `mcp/`, `references/`의 배포 문서, `docs/contract.md`, `package.json`)만 넣었습니다. 데모 영상·개발용 문서·테스트는 빼서 원본 저장소(약 30 MB)보다 작습니다(약 3 MB). 본문은 원본 그대로입니다.
- 라이선스 파일 이름을 다른 스킬과 맞춰 `LICENSE.txt`로 바꿨습니다.
- MCP 서버(`mcp/server.py`)는 포함만 되어 있고 등록하지 않았습니다. 스킬은 스크립트를 직접 실행하는 방식으로 동작합니다.

### brand-style-slides

"Stripe 느낌으로", "Apple 스타일로"처럼 브랜드 디자인을 골라 발표자료를 만드는 스킬입니다. 실행할 때 VoltAgent의 [awesome-design-md](https://github.com/VoltAgent/awesome-design-md)(MIT)에서 브랜드별 `DESIGN.md`를 내려받아, 색·글꼴·여백·분위기를 16:9 슬라이드 규칙(제목 28~40pt, 본문 14~18pt, 강조색은 장당 1~2곳)으로 바꿔 적용합니다. 디자인 분위기만 빌리고 해당 회사의 로고·이름·슬로건은 쓰지 않으며, 사내 보고서는 현황 → 문제 → 개선방안 → 기대효과 흐름을 기본으로 합니다.

실행 시 `git clone`으로 GitHub에 접속하므로 네트워크가 필요하고, 디자인 데이터는 저장소에 넣지 않았습니다.

```
/ai-skills:brand-style-slides Stripe 느낌으로 분기 실적 보고 슬라이드 만들어줘
```

### Superpowers

브레인스토밍 → 계획 → TDD 구현 → 리뷰 → 마무리로 이어지는 개발 흐름을 스킬로 묶은 모음입니다.

| 스킬 | 하는 일 |
|---|---|
| `using-superpowers` | 다른 스킬을 언제 쓰는지 알려 주는 입문 스킬 |
| `brainstorming` | 구현 전에 질문으로 요구사항과 설계를 다듬음 |
| `writing-plans` | 설계를 작은 작업 단위의 구현 계획으로 작성 |
| `executing-plans` | 계획을 단계별로 실행하고 체크포인트에서 점검 |
| `subagent-driven-development` | 작업마다 서브에이전트에 맡기고 리뷰하며 진행 |
| `dispatching-parallel-agents` | 서로 독립적인 작업을 병렬 에이전트로 처리 |
| `test-driven-development` | 실패하는 테스트 → 구현 → 리팩터링 순서 강제 |
| `systematic-debugging` | 원인 추적 중심의 4단계 디버깅 |
| `verification-before-completion` | 완료라고 말하기 전에 실제로 확인 |
| `requesting-code-review` | 코드 리뷰 요청 |
| `receiving-code-review` | 받은 리뷰를 검증하며 반영 |
| `using-git-worktrees` | 격리된 git worktree에서 작업 |
| `finishing-a-development-branch` | 머지·PR·정리 중 선택해 브랜치 마무리 |
| `writing-skills` | 새 스킬을 만들고 테스트 |
| `diagnosing-superpowers` | Superpowers가 기대대로 동작하지 않을 때 세션을 진단 |

#### 원본과 다른 점

- 원본은 `superpowers` 플러그인이라 스킬 이름이 `superpowers:brainstorming`처럼 됩니다. 여기서는 `ai-skills` 플러그인에 들어 있으므로 `ai-skills:brainstorming`이 됩니다. 본문에서 다른 스킬을 가리키는 `superpowers:` 접두어는 지우고 `brainstorming`처럼 이름만 남겼습니다. mattpocock 스킬도 같은 방식으로 서로를 부릅니다.
- 원본 플러그인은 세션이 시작될 때 `using-superpowers` 내용을 자동으로 넣어 주는 SessionStart 훅이 있습니다. 이 플러그인에는 훅을 넣지 않았으므로, 스킬은 설명(description)에 맞는 요청이 들어올 때 불립니다. 훅까지 원본 그대로 쓰려면 아래 [원본 플러그인을 쓰고 싶을 때](#원본-플러그인을-쓰고-싶을-때)를 보세요.

### impeccable

이미 있는 화면을 대상으로 디자인을 검토하고 다듬는 스킬입니다. 명령과 대상을 함께 줍니다.

```
/ai-skills:impeccable critique 가격 카드
/ai-skills:impeccable polish 설정 화면
/ai-skills:impeccable bolder 랜딩 페이지 히어로
```

| 분류 | 명령 |
|---|---|
| 방향 조정 | `bolder` `quieter` `distill` `colorize` `typeset` `layout` `animate` `delight` `overdrive` |
| 검토 | `critique`(UX 점수 리뷰), `audit`(접근성·성능·반응형 기술 점검) |
| 마무리 | `polish` `harden` `clarify` `adapt` `optimize` `onboard` |
| 브라우저에서 바로 바꾸기 | `live`, `generate` |
| 계획·준비 | `shape` `init`(`PRODUCT.md` 작성) `document`(`DESIGN.md` 작성) `extract` |

프로젝트마다 `/ai-skills:impeccable init`을 먼저 한 번 실행하면 이후 명령이 그 내용을 참고합니다. `/ai-skills:impeccable`만 입력하면 명령 목록이 나옵니다.

#### frontend-design과의 차이

frontend-design은 새 화면을 처음 만들 때 방향을 잡아 주는 짧은 지침이고, impeccable은 기존 화면을 명령 단위로 검토·수정하는 데 강합니다. 기존 화면을 다시 디자인하는 요청에는 impeccable이 불리도록 frontend-design의 설명을 좁혀 두었습니다. 새 화면을 만드는 요청은 impeccable의 설명에도 해당하므로 둘 중 어느 쪽이든 불릴 수 있습니다. 확실하게 고르려면 `/ai-skills:impeccable …`, `/ai-skills:frontend-design`처럼 직접 호출하세요.

#### 원본과 다른 점

- 스킬은 세션마다 `scripts/impeccable` 실행기를 먼저 돌립니다. 이 실행기는 처음 실행할 때 플랫폼에 맞는 엔진 바이너리를 GitHub 릴리스에서 내려받아 `scripts/bin/`에 두고, `scripts/engine-checksums.txt`의 SHA-256 값으로 검증합니다. 이 폴더는 `.gitignore`로 제외했습니다. 내려받기가 막힌 환경에서는 스킬이 `PRODUCT.md`·`DESIGN.md`를 직접 읽는 방식으로 대신 동작합니다.
- 에이전트가 UI 파일을 고칠 때마다 검사를 돌리는 디자인 훅은 넣지 않았습니다. 훅까지 쓰려면 아래 [원본 플러그인을 쓰고 싶을 때](#원본-플러그인을-쓰고-싶을-때)를 보세요.

## 사용법

### 설치 (처음 한 번)

claude.ai 계정에 플러그인을 추가하면 클라우드 세션과, 같은 계정으로 로그인한 Claude Code에 함께 들어옵니다.

1. [claude.ai/customize/plugins](https://claude.ai/customize/plugins)에서 **Add → Add marketplace**를 누르고 `dltpdhks1/ai-skills`를 입력합니다.
2. 목록에 나타난 `ai-skills` 플러그인을 추가합니다.
3. 새 세션부터 적용됩니다. 이미 열려 있는 Claude Code 세션에서는 `/reload-plugins`를 실행합니다.

claude.ai에서 추가한 마켓플레이스는 자동 업데이트가 기본으로 켜져 있어, main에 합친 변경이 이후 세션에 들어옵니다.

claude.ai 계정으로 로그인하지 않은 Claude Code(API 키 사용 등)에서는 아래처럼 직접 설치합니다(Claude Code 2.1.275 이상). 이렇게 설치한 플러그인은 클라우드 세션에 들어가지 않습니다. 자동 업데이트가 꺼져 있으므로 `/plugin`의 Marketplaces 탭에서 켜 두세요.

```
/plugin install ai-skills --marketplace dltpdhks1/ai-skills
```

### 쓰는 법

스킬 이름 앞에 플러그인 이름 `ai-skills:`가 붙습니다.

```
/ai-skills:brainstorming 로그인 기능을 만들고 싶어
```

설명(description)에 맞는 요청에는 Claude가 알아서 부르기도 합니다. 확실하게 고르려면 위처럼 직접 호출하세요.

### 같은 스킬이 두 번 잡히지 않게

이 플러그인에 든 스킬의 원본 플러그인(Superpowers, frontend-design, impeccable)을 함께 켜 두면 같은 스킬이 두 번 잡혀 어느 쪽이 불릴지 알기 어렵습니다. claude.ai/customize/plugins와 `/plugin`에서 원본 플러그인은 꺼 두세요.

claude.ai에 따로 올린 스킬(예: brand-style-slides)도 Claude Code에서 함께 보입니다. claude.ai 채팅에서 쓰지 않는다면 지워도 됩니다.

### 원본 플러그인을 쓰고 싶을 때

Superpowers의 세션 시작 훅이나 impeccable의 디자인 훅까지 원본 그대로 쓰려면 원본 플러그인을 설치합니다. ai-skills와 함께 켜 두면 같은 스킬이 두 번 잡힌다는 점을 감안하세요.

```
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

```
/plugin marketplace add pbakaus/impeccable
/plugin install impeccable@impeccable
```

### 파일로 복사해서 쓰기

플러그인을 쓸 수 없는 곳에서는 스킬 폴더를 프로젝트의 `.claude/skills/`나 `~/.claude/skills/`에 복사합니다. 이때는 `ai-skills:` 없이 스킬 이름만으로 부릅니다. 폴더 안의 `LICENSE.txt`(impeccable은 `NOTICE.md`도)를 함께 복사하고, 서로 부르는 스킬(Superpowers 전체, mattpocock 스킬 묶음)은 함께 복사하세요. 복사본은 자동으로 업데이트되지 않습니다.

```bash
cp -r skills/* /path/to/project/.claude/skills/
```

### claude.ai 채팅

스킬 폴더(`skills/<이름>`)를 zip으로 묶어 [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)의 안내대로 업로드합니다. 올린 스킬은 자동으로 업데이트되지 않습니다.

## 라이선스

각 스킬 폴더의 `LICENSE.txt`를 따릅니다. 스킬을 복사하거나 배포할 때 이 파일을 함께 유지하세요.

- `frontend-design`: Apache License 2.0
- Superpowers 스킬: MIT License, Copyright (c) 2025 Jesse Vincent
- `impeccable`: Apache License 2.0, Copyright Paul Bakaus. 일부 참고 문서(`ios.md`, `android.md`)의 출처는 폴더 안 `NOTICE.md`에 있습니다.
- `find-skills`: MIT License, Copyright (c) 2026 Vercel, Inc.
- `grilling`, `grill-me`, `grill-with-docs`, `improve-codebase-architecture`, `handoff`, `domain-modeling`, `codebase-design`: MIT License, Copyright (c) 2026 Matt Pocock
- `ffmpeg-skill`: MIT License, Copyright (c) 2026 kajisho5
- `AGENTS.md`: MIT License (multica-ai/andrej-karpathy-skills)
- `brand-style-slides`: 스킬 본문은 이 저장소 소유자가 작성했습니다. 실행 시 내려받는 VoltAgent/awesome-design-md는 MIT 라이선스입니다.
