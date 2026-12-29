# My Project — 작업 규칙

사용자 개인 딜 관리 앱. `index.html` 하나로 된 PWA(서비스 워커 `sw.js`)이고, 데이터는 **비공개 저장소 `kjsh1028/myproject-data`의 `data.json`**에 있다(2026-12-29 이전). 이 저장소는 공개이므로 자료를 두지 않는다. 딜 등록·수정은 비공개 저장소에서 한다.

## 커밋·푸시
- main 브랜치에 바로 커밋·push한다(앱이 main의 `index.html`을 읽는다. 자료 저장소도 main에 바로 push).
- 고치기 직전과 push 직전에 `git pull origin main` — 특히 `myproject-data`는 앱이 data.json을 자동 저장하므로 필수.
- 커밋 메시지는 한국어로 쓴다.
- 앱 코드(`index.html`) 변경은 사용자 승인 후 반영하고, 버전 표시(v9.x)를 올린다.

## data.json (비공개 저장소 myproject-data)
- 구조: `deals`, `people`, `deleted`(삭제한 딜 id 목록).
- v9.8부터 딜의 상태는 **분류(`category`: important/normal/hold/drop/closing)만** 쓴다. `stage`는 화면에서 없앴고 기존 값만 남아 있다(새 딜은 빈 값). 진행 중 = 중요·일반.
- 앱은 열 때 id 기준으로 합치며 `updatedAt`이 늦은 쪽을 쓴다 → 딜을 고치면 그 딜의 `updatedAt`을 오늘(YYYY-MM-DD)로 올린다. 다른 딜은 건드리지 않는다.
- 저장은 `json.dump(..., ensure_ascii=False, indent=2)`, 파일 끝 줄바꿈 유지. 커밋 전 `git diff`로 의도한 줄만 바뀌었는지 확인.
- 새 딜 id: `Date.now().toString(36)` + 무작위 3자. 필드는 work-baseline-rules 스킬 2-7장 참고.
- "○○ 진행 기록에 적어 줘" → 그 딜의 `progress`에 `{id, date, content, next, status(진행중·완료·대기·참고), by:"Claude"}` 한 줄 추가.

## 드라이브 연동 (`tools/drive-sync.gs`, Apps Script)
- 진행 중 딜(분류 중요·일반)의 폴더 바로가기를 「01_현재 검토 중 프로젝트」에 자동으로 넣고 뺀다(앱 즉시 호출 + 매일 점검). 폴더 자체는 옮기지 않는다.
- Claude의 드라이브 커넥터는 Claude가 만들지 않은 항목을 옮기거나 지울 수 없다 → **드라이브 정리 작업함** 사용: 비공개 저장소 `myproject-data`의 `tools/drive-ops.json`의 `ops`에 작업을 추가하면 `runDriveOps`가 매일 1회(상해 04:15 = 한국 05:15) 실행한다. 급하면 사용자가 편집기에서 `runDriveOps` 직접 실행.
  - 작업 형식: `{"id","op":"mkdir","parent","name"}`, `{"id","op":"move","target","to","name"?}`, `{"id","op":"rename","target","name"}`, `{"id","op":"trash","target"}`, `{"id","op":"tag","target","tag":"최신본|보냄|받음|없음","note"?}`(파일 설명 첫 줄 표시, 본인 소유만). `note`는 설명용.
  - `id`는 한 번 실행되면 다시 실행되지 않으므로 새 작업에는 새 id를 쓴다. 기존 항목은 지우지 않는다.
  - 휴지통만 허용(영구 삭제 없음), 본인 소유 항목만 처리. 휴지통 작업 전 대상 폴더를 다시 조회해 확인한다.
  - 결과는 드라이브 시트 「_My Project 동기화 기록」(1oh3U5cibYT0SrtdTjTxE5fTEK2qM1SNPIaCtTUWV86o)에 남는다.
- 앱 「문서」 탭(v9.11): 딜 폴더 파일 목록을 웹 앱 `op=list`로, 최신본·보냄·받음 표시를 `op=tag`로 읽고 쓴다. 표시는 파일 「설명」 첫 줄 `#최신본 · YYYY-MM-DD · 메모` 형식이고, 「최신본」 파일이 딜 상세 「현재 상황」 카드의 「최종 문서」로 나온다. Claude가 딜 폴더에 최종 문서를 저장할 때는 이 형식으로 설명을 붙인다.
- 현황 탭(v9.12)의 「최근 표시 문서」는 웹 앱 `op=recent`가 「문서 색인」 탭을 읽어 준다(색인은 하루 1회 갱신이라 앱에서 막 붙인 표시는 다음 날 반영). doGet을 고치면 Apps Script에서 새 버전으로 **배포**까지 해야 웹 앱에 반영된다.
- 문서 색인: `runDriveOps` 뒤(또는 `exportDocIndex` 직접 실행) 진행 중 딜 폴더의 파일 목록이 기록 시트 「문서 색인」 탭에 쓰인다(딜ID·파일ID·파일명·경로·수정일시·크기·설명 첫 줄·본인 소유). 드라이브 커넥터는 검색 결과를 5건씩만 주므로, 최신본 표시 작업은 이 탭을 Sheets로 읽어 고른 뒤 작업함에 `tag`로 넣는다. 이미 표시된 파일은 덮어쓰지 않고, 애매한 것은 사용자에게 묻는다.
- LegalTrack(kjsh1028/Legaltrack)도 같은 방식의 작업함이 있다. 드라이브 정리 요청은 어느 쪽 폴더인지 구분해 해당 작업함에 적는다(My Project는 `myproject-data/tools/drive-ops.json`).

## 세션
- 대화 인계 메모: 드라이브 myproject/세션 인계 폴더(1ATijQ2DSoPDCutFCXWeTXYz_EF6R1V24).
- 설명·보고는 한국어로 한다.
- 스크립트는 스크립트 속성 `GH_TOKEN`(myproject-data 읽기)으로 비공개 자료를 읽는다. 확인은 편집기에서 `checkConnection` 실행(읽기만).
