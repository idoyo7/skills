# skills

Claude Code 개인 스킬과 부속 유틸리티 모음. 일부 스킬은 Codex에서도 쓴다. 스킬은 디렉토리 하나가 단위고, 각 디렉토리의 `SKILL.md`가 본문이다.

## 설치

```bash
git clone https://github.com/idoyo7/skills.git ~/src/skills
~/src/skills/install.sh
```

`install.sh`는 `SKILL.md`를 가진 디렉토리마다 `~/.claude/skills/<이름>` 심링크를 걸어준다. 이미 같은 이름의 실디렉토리가 있으면 건너뛰고 알려주니, 수동으로 치운 뒤 다시 돌리면 된다.

스킬 디렉토리에 `.codex-skill` 파일이 있으면 Codex에도 걸어준다. `${CODEX_HOME:-~/.codex}` 디렉토리가 이미 있을 때만 `skills/<이름>` 링크를 만들고, Codex를 쓰지 않는 머신에는 아무것도 만들지 않는다. 지금은 `memo/`와 `wiki/`가 해당한다.

Codex에서는 `$memo`, `$wiki`로 명시 호출한다. 새 환경의 검색 경로, `main` 반영 확인, Outline 설정은 [Codex 스킬 추가·원격 환경 가이드](docs/codex-skills.md)를 따른다.

스킬 밑에 `agents/` 디렉토리가 있으면 그 안의 `*.md`도 `~/.claude/agents/`에 심링크한다. 스킬이 `Agent` 도구로 부르는 서브에이전트는 거기 있어야 인식되기 때문이다. 규칙은 스킬과 같다 — 같은 이름의 실파일이 있으면 건너뛰고 알린다.

## 수록 스킬

| 디렉토리 | 호출 이름 | 설명 |
|---|---|---|
| `wwe/` | `/wwe` | 마크다운 윤문·구조 재작성·Astra xhigh 전면 재개편 handoff(v1.8). 한국어 명확성 지침을 모든 편집 경로에 공통 적용 |
| `jondae/` | `/jondae` | 어투를 존댓말로 맞추는 마무리 패스 (`안된다 → 안됩니다`). 종결어미만 바꾸고 구조·수치·코드는 바이트 보존, 검증은 스크립트가 강제 |
| `memo/` | `/memo` | Memos(usememos) 메모 서비스 조회·검색·저장·수정·삭제. `scripts/memo.py` 하나가 REST API를 호출하고, 서비스 주소와 토큰은 사용자 홈의 `~/.config/memo.json`에만 둔다. Claude Code와 Codex 공용 |
| `wiki/` | `/wiki` | Outline 위키(셀프호스팅)의 문서 조회·검색·저장·수정·이동·삭제와 이미지 업로드. 긴 문서는 wiki, 짧은 메모는 memo. `scripts/wiki.py` 하나가 REST API를 호출한다. outline-vm 포크 위키의 도식 코드 블록 작성 규칙은 `wiki/references/diagrams.md`에 있다. 서비스 주소와 API 키 위치는 사용자 홈의 `~/.config/outline.json`에만 둔다. Claude Code와 Codex 공용 |
| `clean_mac/` | `/clean_mac` | 맥 로컬 디스크 정리(v1.0). Go·pnpm·npm·pip·brew 캐시, 앱 캐시, `/private/tmp` 빌드 산출물, Docker 이미지·빌드 캐시를 dry-run 표로 보여주고 승인된 모듈만 지운다. 다른 Claude 세션 스크래치패드와 방치된 `node_modules` 는 모듈마다 따로 승인받는다. macOS 전용 |

`wwe`의 일반 윤문과 구조 재작성에는 Codex가 필요하지 않다. 일반 윤문은 Claude Code와 `humanize-korean` 플러그인을 사용하고, 구조 재작성은 Claude Code에서 수행한다. Codex CLI는 선택 기능인 Astra 최종 퇴고에만 필요하다.

## 수록 훅

`install.sh`가 스킬 심링크에 이어 각 훅의 설치(심링크)와 `settings.json` 등록까지 처리한다. 어느 이벤트에 등록될지는 훅 디렉토리 안의 `hook.conf`가 선언한다.

| 디렉터리 | 이벤트 | 설명 |
|---|---|---|
| `hooks/reply-check/` | Stop | 마지막 assistant 메시지의 한국어 산문을 네 축(무생물 주어·반복 구절·긴 문장·구조 패턴)으로 검사. 기본(advise) 모드는 그 자리에서 막지 않고 세션별 pending 파일에 사유만 남긴다 — Stop 훅은 답변이 이미 표시된 뒤라 그 자리에서 막으면 답을 두 번 보게 되기 때문. `REPLY_CHECK_MODE=block`으로 예전 동작(즉시 재작성 요청)으로 되돌릴 수 있다 |
| `hooks/reply-hint/` | UserPromptSubmit | `reply-check`가 advise 모드에서 남긴 pending 힌트를 다음 사용자 턴 시작 시 읽어, 모델에게만 보이는 컨텍스트로 끼워 넣는다 |

훅 설치만 건너뛰려면 `install.sh --no-hooks`로 실행한다.

## 출력 스타일

`install.sh`가 `output-styles/*.md`를 `~/.claude/output-styles/`에 심링크한다. 실제 적용은 자동이 아니다 — `/output-style` 명령이나 `settings.json`의 `"outputStyle"` 값으로 직접 고른다.

| 파일 | 설명 |
|---|---|
| `output-styles/korean-plain.md` | `reply-check`가 사후에 잡는 패턴(긴 문장, 수사 의문 종결, AI 서명구, 습관어 시드 등)을 답변을 쓰기 전에 반영하는 지침. 재작성 자체를 줄이는 예방 쪽 대응이다 |

## 유틸리티

| 디렉토리 | 설명 |
|---|---|
| [`warmup/`](warmup/) | Claude Code와 Codex의 5시간 사용 구간을 평일 고정 시각에 맞추는 macOS launchd / Ubuntu systemd 자동화와 설치 가이드 |

## 은퇴한 스킬·훅

[`deprecated/`](deprecated/)에 보관만 하고 설치하지 않는다. `install.sh`를 다시 돌리면 예전에 걸어둔 링크와 `settings.json` 등록을 걷어낸다.

| 디렉토리 | 은퇴일 | 사유 |
|---|---|---|
| `deprecated/freeze/` | 2026-09-23 | Claude Code에 한도 리셋 후 자동 재개가 기본으로 들어와서 |
| `deprecated/hooks/workflow-arm/` | 2026-09-23 | freeze 예약을 강제하던 훅이라 freeze와 함께 은퇴 |

## 스킬 추가하기

디렉토리 하나 만들고 `SKILL.md`에 frontmatter(`name`, `description`)를 채운 뒤 `install.sh`를 다시 돌린다.

Codex에도 설치할 스킬에는 빈 `.codex-skill` 파일을 함께 추가한다. 이 마커는 이 레포의 설치 스크립트가 읽는 파일이다. 새 스킬 작성부터 `main` 반영 확인, Codex 등록, 원격 환경의 `wiki` 호출 검증까지는 [상세 가이드](docs/codex-skills.md)에 정리했다.
