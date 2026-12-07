# 도식 코드 블록 (outline-vm 위키)

위키가 공식 이미지가 아니라 [outline-vm](https://github.com/idoyo7/outline-vm) 포크 이미지(`1.12.0-vm.N`)로 돌 때만 해당한다. 포크는 언어가 `flow`·`seq`·`lane`·`kpis`·`badge`·`bar`인 코드 블록의 JSON 본문을 블로그(study-hugo)와 같은 엔진으로 브라우저에서 그린다. Mermaid 블록과 같은 방식이라 문서를 열면 그림만 보이고, Esc로 접히며, Mod-Enter로 코드를 고친다. 공식 이미지로 되돌리면 같은 블록이 JSON 코드 블록으로 남을 뿐 데이터는 잃지 않는다.

이미지 첨부(`upload-image`)와는 다르다. 첨부는 정적 그림이고, 도식 코드 블록은 문서 본문의 JSON을 고치면 그림이 바로 바뀐다. 숫자를 그림으로 보여 줄 때는 코드 블록을 먼저 고려한다.

## 넣는 법

`create`·`update`·`upsert`의 `--file` 마크다운에 펜스를 그대로 쓴다.

````markdown
```lane
{ "axis": { "kind": "linear", "max": 12, "unit": "k", "ticks": [0, 3, 6, 9, 12] },
  "lanes": [ { "label": "Firehose", "segments": [ { "start": 0, "end": 10.158, "label": "$10,158", "kind": "store" } ] } ] }
```
````

에디터에서는 ```` ```flow ```` 뒤에 스페이스를 치거나(Enter로는 안 바뀐다) 코드 블록 언어 드롭다운에서 "Flow diagram" 등을 고른다. 문서에 이미 있는 블록을 고칠 때는 `get --markdown`으로 받은 본문에서 그 펜스 안의 JSON만 바꾼다.

## 종류별 spec

| 언어 | 쓰는 곳 | 최소 형태 |
|---|---|---|
| `kpis` | 머리 숫자 2~5개, 전후 비교 | `{"items":[{"label":"현재 월 비용","value":"$10,158","sub":"…","tone":"good"}]}` (`tone`: good·bad) |
| `lane` (linear) | 양·범위 비교, 기준선 | `{"axis":{"kind":"linear","max":32,"unit":"","ticks":[0,8,16,24,32]},"lanes":[{"label":"…","sub":"…","segments":[{"start":0,"end":12,"label":"12~32","kind":"proc"},{"start":12,"end":32,"kind":"proc","style":"hatch"}]}],"markers":[{"at":24,"label":"상한 24"}],"note":"가로축: …","caption":"…"}` |
| `lane` (category) | 열(단계·상태)별 배치 | `{"axis":{"kind":"category","cols":["A","B"]},"lanes":[{"label":"…","segments":[{"col":0,"w":1,"label":"…"}]}]}` (`w`는 0 초과 열 개수 이하) |
| `flow` | 구성·경로 | `{"nodes":[{"id":"a","col":0,"row":0,"label":"…","sub":"…","kind":"src"}],"edges":[{"from":"a","to":"b","label":"…"}],"groups":[{"id":"g","label":"…","members":["a"]}]}` |
| `seq` | 주고받는 순서 | `{"participants":[{"id":"c","label":"…"}],"steps":[{"msg":["c","s"],"label":"1. 쓰기"},{"note":["s"],"lines":["…"]},{"alt":"…","steps":[…],"elseSteps":[…]}]}` |
| `bar` | 0~100% 비율 | `{"rows":[{"label":"…","a":87.0,"text":"87%"}]}` (`b`는 오른쪽에서 채우는 둘째 몫) |
| `badge` | 상태 표시 | `{"items":[{"text":"지원","tone":"good"}]}` (`tone`: good·bad·warn·info) |

색은 `kind`로 고른다. 블로그에서 쓰는 값은 `src`·`proc`·`store`·`query`·`sink`다. 공통으로 `caption`(그림 아래 문장)과 `font`(글자 배율 0.5~3)를 받는다. flow 노드 id와 그룹 id는 비어 있지 않은 문자열이고 겹치면 안 된다(노드와 같은 id의 그룹은 허용). seq 단계는 `msg`·`note`·`alt` 중 하나만 쓴다. 검증 상한(문자열 600자, 배열 200개, 블록당 그리는 양 400단위, 숫자 범위)은 포크의 `docs/VM_DIAGRAMS.md`에 있다. 상한을 넘거나 참조가 틀리면 그림 대신 오류 문구가 나온다.

## 그래프 규칙

숫자가 맞아도 크기와 범위가 안 읽히면 그래프로 실패다. 다음을 지킨다.

- 양·범위를 비교할 때는 `lane` linear 축을 쓴다. `ticks`와 `unit`을 주고 `note`에 "가로축: 천 달러/월"처럼 축을 적는다.
- 확정값이나 범위의 아래 끝은 진한 막대(`start` 0 → 값)로, 범위의 위 끝까지는 같은 lane의 둘째 세그먼트에 `"style":"hatch"`를 준다.
- 라벨은 넓은 세그먼트에 단다. 세그먼트 폭은 대략 `값/max×640px`이고 110px보다 좁은 세그먼트에 라벨을 달면 글자가 한 자씩 접힌다. 좁으면 hatch 세그먼트나 lane `sub`로 옮긴다.
- 기준선은 `markers`로 긋고, 같은 값의 tick은 빼서 글자가 겹치지 않게 한다.
- `bar`는 0~100% 비율에만 쓴다. 금액·건수·파드 수·시간을 `bar`로 그리면 축이 없어 크기가 안 읽힌다.
- 표·매트릭스, 시계열 곡선, 산점도는 6종으로 바꾸지 않는다. 원래 이미지나 표가 낫다.
- 한 절에 그래프 하나. `caption`은 그래프가 말하는 결론 한 문장에 읽는 법(진한 막대·빗금·세로선의 뜻)을 붙인다. 색에 뜻을 실었으면 caption에 적고, 아니면 한 그래프 안 lane의 `kind`를 맞춘다.
- 숫자는 그 그림을 만든 원본 데이터(스크립트·JSON·CSV)에서 가져온다. 이미지에서 숫자를 옮겨 적지 않는다.

## 올리기 전 확인

1. 검증: 포크 작업 트리가 있으면 `bash <outline-vm>/scripts/vm-check.sh 문서.md`로 문서 안의 모든 도식 블록을 에디터와 같은 검증기·렌더러로 돌린다. 실패하면 종료 코드 1이다.
2. 미리보기: 같은 컬렉션에 임시 문서를 `create`로 만들어 브라우저에서 데스크톱 폭과 폰 폭(약 390px)으로 본다. 확인 뒤 `delete`로 지운다.
3. 적용: `get --markdown`으로 원문을 받아 그래프 펜스를 넣을 위치(절 첫 문단 뒤나 표 바로 앞)에만 끼운다. 원문과 비교해 끼운 줄 외에 바뀐 곳이 없는지 확인하고 `update`한다. 다시 조회해 펜스 수를 센다.
4. 문서가 다른 스크립트로 다시 올라가는 문서라면 그 원본 마크다운에도 같은 블록을 넣는다. 위키에서만 고치면 다음 동기화 때 사라진다.

## 화면 폭

폭 600px 이하 화면에서는 flow·seq·lane 도식을 viewBox 폭의 0.85배 아래로 줄이지 않고 도식 안에서 가로로 스크롤한다. 데스크톱에서는 본문 폭에 맞춰 줄인다. 도식 영역은 Tab으로 들어가 방향키로 스크롤할 수 있고, 인쇄할 때는 최소 폭이 걸리지 않는다.
