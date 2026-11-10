# Codex 스킬 추가와 원격 환경 설정

이 레포의 스킬을 `main`에 추가하고 Codex에서 호출하는 절차다. `wiki`를 예로 든다. 레포에 스킬 파일이 있어야 하고, 실행 환경의 Codex가 그 파일을 발견해야 하며, Outline 요청을 보내는 환경에 설정과 자격증명이 있어야 한다.

## 1. 스킬 파일을 main에 포함하기

이 레포에서는 스킬마다 루트 바로 아래에 디렉토리를 만든다.

```text
wiki/
├── SKILL.md
├── .codex-skill
├── scripts/
│   └── wiki.py
└── tests/
    └── test_wiki.py
```

`SKILL.md`에는 이름과 사용 조건을 적는다. 스크립트와 테스트는 해당 스킬에 필요한 경우 추가한다.

```markdown
---
name: example-skill
description: "어떤 요청에 이 스킬을 쓰며 어떤 결과를 만드는지 설명한다."
---

# 작업 절차

필요한 입력, 실행 순서, 결과 확인 방법을 적는다.
스크립트 경로는 이 SKILL.md가 있는 디렉토리를 기준으로 지정한다.
```

Codex 설치 대상이면 빈 마커 파일도 만든다.

```bash
touch example-skill/.codex-skill
```

`.codex-skill`은 이 레포의 `install.sh`가 읽는 선택 표시다. Codex 자체의 메타데이터가 아니다. 설치 스크립트는 `*/SKILL.md`와 `*/.codex-skill`을 찾으므로 별도 목록을 코드에 등록할 필요는 없다. README의 수록 스킬 표에는 설명을 추가한다.

서비스 주소와 토큰은 사용자 홈의 설정 파일에 둔다. 레포에는 예시 주소와 설정 형식만 적는다. 스킬 파일·스크립트·필요한 테스트·README 변경을 검토한 뒤 레포의 변경 반영 절차에 따라 `main`에 포함한다.

반영 여부는 레포 루트에서 확인한다. `origin/main`은 `fetch` 이후의 원격 상태다.

```bash
git fetch origin main
git ls-tree -r --name-only origin/main -- wiki/
git show origin/main:wiki/SKILL.md
git show origin/main:wiki/.codex-skill
```

마지막 명령은 빈 마커 파일을 읽으므로 출력 없이 성공하는 것이 정상이다. `wiki/SKILL.md`, `wiki/.codex-skill`, `wiki/scripts/wiki.py`가 목록에 있어야 한다.

## 2. 실행 환경의 Codex에 등록하기

### 이 레포의 설치 스크립트 사용

새로 설치하는 환경의 예시다. 이미 clone했다면 기존 레포 경로를 사용한다.

```bash
git clone --branch main https://github.com/idoyo7/skills.git ~/src/skills
mkdir -p "${CODEX_HOME:-$HOME/.codex}"
bash ~/src/skills/install.sh --no-hooks
test -f "${CODEX_HOME:-$HOME/.codex}/skills/wiki/SKILL.md"
```

`install.sh`는 Codex 홈이 이미 있을 때 `.codex-skill`이 있는 디렉토리를 `<Codex 홈>/skills/<이름>`에 연결한다. 위 `mkdir`는 새 머신에서도 이 조건을 충족시킨다. 같은 이름의 실디렉토리나 실파일이 있으면 덮어쓰지 않고 `skip`을 출력하므로 설치 로그를 확인한다.

이 스크립트는 Claude Code 스킬·에이전트·출력 스타일 링크도 설치한다. `--no-hooks`는 훅 설치 단계를 생략하며, 기존에 설치한 은퇴 스킬·훅 정리는 여전히 실행한다.

### 공식 문서의 검색 경로로 직접 등록

현재 [공식 스킬 문서](https://learn.chatgpt.com/docs/build-skills)는 사용자 범위에 `~/.agents/skills`, 레포 범위에 `.agents/skills`를 안내하며 스킬 디렉토리의 심링크를 지원한다. 이 레포의 설치 경로인 `~/.codex/skills`는 아래 검증 환경에서 인식됐지만, 모든 Codex 환경에서 같다고 가정하지 않는다.

설치 스크립트를 쓰지 않고 사용자 범위로 등록하려면 다음과 같이 연결한다. 기존에 같은 이름의 파일이나 링크가 있으면 `ln`이 실패하므로 먼저 연결 대상을 확인한다.

```bash
mkdir -p ~/.agents/skills
ln -s ~/src/skills/wiki ~/.agents/skills/wiki
test -f ~/.agents/skills/wiki/SKILL.md
```

레포 안에서만 발견되게 하려면 레포 루트에서 다음 상대경로 링크를 만든다. 이 링크를 `main`에 포함하면 clone한 환경에서도 같은 레포 구조를 가리킨다. 이 레포는 아직 이 방식을 기본 설치로 사용하지 않는다.

```bash
mkdir -p .agents/skills
ln -s ../../wiki .agents/skills/wiki
test -f .agents/skills/wiki/SKILL.md
```

위 등록 방식 중 환경에 맞는 하나를 선택한다. 여러 검색 경로에 같은 이름을 중복 등록하면 스킬이 여러 개 표시될 수 있다. 공식 레포 검색은 현재 작업 디렉토리에서 레포 루트까지의 `.agents/skills`를 대상으로 하므로, 레포 범위 등록을 쓸 때는 해당 레포 안에서 Codex를 실행한다.

Codex에서 `$wiki`로 명시 호출한다. 새 스킬이 표시되지 않으면 Codex를 다시 시작한다. `SKILL.md`의 `name: wiki`가 호출 이름이다.

## 3. 원격 환경에 Outline 설정하기

`~/.config/outline/token`이 이미 있으면 같은 파일을 사용한다. `wiki.py`는 서비스 주소를 알아야 하므로 `~/.config/outline.json`도 필요하다.

```json
{
  "base_url": "https://wiki.example.com",
  "token_file": "~/.config/outline/token",
  "timeout_seconds": 20
}
```

실제 Outline 주소로 `base_url`을 바꿔 설정 파일에 저장한다. 토큰 파일은 API 키 한 줄만 담는다. 두 파일은 Codex가 명령을 실행하는 사용자 홈에 있어야 한다. 설정 파일을 다른 위치에 둘 때는 `OUTLINE_CONFIG`로 지정한다.

```bash
test -r ~/.config/outline.json
test -s ~/.config/outline/token
chmod 600 ~/.config/outline.json ~/.config/outline/token
```

Python 3.9 이상과 표준 라이브러리만 필요하다. 별도 Python 패키지나 MCP 서버 설치는 필요하지 않다. 읽기 검증에는 `collections:read`가 필요하며, 문서 조회·검색에는 `documents:read`가 필요하다. 나머지 작업별 스코프는 [wiki 스킬 지침](../wiki/SKILL.md)의 설정을 따른다. `auth.info`는 `doctor`에서 사용자·팀 이름을 표시할 때만 필요하다.

원격 서버의 Codex CLI는 그 서버에서 실행되는 사용자의 파일을 읽는다. Codex Cloud를 사용한다면 별도의 실행 환경에 스킬, 설정 파일, 토큰 파일을 준비해야 한다. 다른 서버에 파일이 있다는 것만으로 Cloud 작업에 전달되지는 않는다. 환경 변경 후에는 publish 또는 republish하고 새 작업에서 확인한다. [공식 Cloud 환경 문서](https://learn.chatgpt.com/docs/environments/cloud-environments)

실제 작업 환경에서 Outline 호스트로 HTTPS 요청이 가능해야 한다. 허용 도메인이나 사설망 경로가 필요한 환경은 그 환경의 네트워크 설정도 맞춘다. Cloud의 HTTP network secret을 등록하는 것과 `wiki.py`가 읽을 토큰 파일을 제공하는 것은 별개다. 이 스크립트는 위 JSON 설정의 `token_file` 또는 `token`을 읽는다.

## 4. 호출과 인증 검증하기

먼저 설치한 경로의 스크립트로 읽기 전용 검사를 한다. 레포 clone 경로를 직접 사용해도 된다.

```bash
python3 ~/src/skills/wiki/scripts/wiki.py doctor
```

성공 기준은 `ok: true`, `authenticated: true`, `collections_readable: true`다. `auth.info`가 없는 키는 `user`와 `team`이 `null`이고 안내 문구가 붙지만, 컬렉션 조회가 성공했다면 인증 검증은 통과다. `write_checked: false`는 정상이며 이 명령으로 쓰기 권한을 검증한 것은 아니다.

이후 Codex 입력창에서 호출한다.

```text
$wiki doctor를 실행해서 설정과 인증, 컬렉션 조회 가능 여부를 확인해 줘.
```

스크립트의 `doctor`는 API 인증과 조회를 확인하고, Codex 안의 `$wiki` 호출은 스킬 발견과 지침 실행을 확인한다. 등록 경로만 보고 API 연결까지 성공했다고 판단하지 않는다.

로컬 모의 서버를 사용하는 기존 회귀 테스트도 실행할 수 있다. 실제 위키 문서를 만들거나 수정하지 않는다.

```bash
python3 -B -m unittest discover -s wiki/tests -p 'test_*.py' -v
```

| 증상 | 확인할 항목 |
| --- | --- |
| Codex에 `wiki`가 없음 | 등록한 검색 경로, 심링크 대상, `SKILL.md`, Codex 재시작 |
| 설치 로그에 Codex 항목이 없음 | `.codex-skill` 마커와 Codex 홈의 존재 여부 |
| 토큰은 있는데 설정 파일 오류 | `~/.config/outline.json`의 `base_url`, `token_file`, `OUTLINE_CONFIG` |
| 401 | API 키가 만료·폐기됐거나 인증이 거부됐는지 |
| 403 | 해당 API 스코프와 계정 권한 |
| 타임아웃 또는 연결 실패 | 실행 환경의 DNS, HTTPS 접근, 사설망 경로, 허용 도메인 |

## 2026-11-10 검증 기록

- GitHub `idoyo7/skills`의 실제 `main`에서 `wiki/SKILL.md`, `.codex-skill`, `scripts/wiki.py`, `tests/test_wiki.py`를 조회했다. 네 파일의 blob SHA는 로컬 `main`과 같았다.
- 검증한 로컬 `main`은 `ee4294e8b6ebf68f32728da1cd5fb474d5fdf814`였다. `wiki` 추가 커밋은 `4f2caff8c6515f47f8bb8283a8c42039fe783171`이다.
- 현재 환경은 Codex CLI `0.167.0`이며 `~/.codex/skills/wiki`가 이 레포의 `wiki/`로 연결돼 있다. 해당 레포를 작업 디렉토리로 지정한 Codex `skills/list` 조회에서 `wiki`의 `enabled: true`와 오류 없음을 확인했다. 이 검사는 모델 실행 없이 스킬 목록만 조회했다.
- 현재 환경의 설정 파일과 권한 `600`인 토큰 파일을 확인했다. `doctor`는 인증과 컬렉션 2개 조회에 성공했다. `auth.info`가 없어 사용자·팀 이름은 생략됐다.
- 기존 회귀 테스트 32개가 통과했다. 실제 서비스의 쓰기 작업은 검증하지 않았다.

이 기록은 현재 연결된 실행 환경에 대한 결과다. 별도 원격 환경에서는 같은 `doctor` 검사와 Codex 호출을 실행해 확인한다.
