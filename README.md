# 2026 비전 당구클럽 연말 동호인 당구 대회 사이트

🎱 **https://vision.cap89.com** · 비전 당구클럽 동호인 3쿠션 대회(2026년 12월 27일)의 안내·참가 신청·대진표·경기 결과 사이트입니다.

> 이 문서는 사이트를 이어서 관리하는 사람을 위한 운영 기록입니다. 비밀번호, 시트 ID 같은 민감한 값은 적지 않습니다.

---

## 1. 전체 구조

```
[GitHub Pages: vision.cap89.com]  ──postMessage──  [숨은 iframe: GAS 웹앱 /exec?bridge=1]  ──→  [구글 시트 DB]
   index.html 한 장 (HTML+CSS+JS)                     Code.gs 서버 함수 16개                   Settings / Players / Matches / Notices
```

| 구분 | 위치 | 설명 |
|---|---|---|
| 프론트엔드 | 이 저장소 `index.html` | HTML·CSS·JS가 한 파일. 프레임워크 없음. `main` 브랜치에 커밋하면 GitHub Pages로 자동 배포 |
| 도메인 | `CNAME` | `vision.cap89.com` |
| 백엔드 | 구글 시트에 연결된 Apps Script 프로젝트 「비전 클럽 당구대회」 | `Code.gs`(서버), `Bridge.html`(iframe 연결), `Index.html`(예전 화면, 현재 미사용) |
| DB | 구글 시트 「2026 비전 당구클럽 대회 DB」 | 시트 4개 + 백업 시트 |

### 통신 방식 (브리지)
1. 페이지가 숨은 iframe으로 `GAS_WEBAPP_URL?bridge=1&origin=…&nonce=…`를 엽니다.
2. GAS `doGet`이 허용된 출처(`https://vision.cap89.com`, `https://jpparkcap89.github.io`)와 nonce를 확인하고 `Bridge.html`을 돌려줍니다.
3. `Bridge.html`이 `MessageChannel` 포트를 넘겨주고, 이후 모든 호출은 포트로 주고받습니다(비밀번호·토큰이 URL에 남지 않음).
4. 프론트와 브리지 양쪽에 허용 함수 목록(`RPC_ALLOWED` / `allowed`)이 있습니다. **서버 함수를 새로 만들면 두 곳 모두에 추가**해야 합니다.
5. 저장 요청은 30초 시간 초과 시 자동으로 다시 보내지 않습니다(중복 저장 방지).

---

## 2. 화면 구성

| 탭 | 함수 | 내용 |
|---|---|---|
| 홈 | `home()` / `hero()` | 대회명, 포스터, 일시·상금·장소·신청 현황 카드, 공지 |
| 대회 안내 | `guide()` | 개요·참가 자격·시상·규정 탭 (Lucian #048 밑줄 탭) |
| 참가 신청 | `application()` | 신청서, 입금 안내, 개인정보 동의 |
| 참가 현황 | `players()` | 공개 승인된 선수 이름·핸디 |
| 대진표 / 경기 결과 | `bracket()` | 32강 단판 토너먼트(어두운 스포츠 화면), 시상 보드·통계 |
| 관리자 | `adminPage()` | 로그인 후 참가자·공지·설정·경기 결과 관리, ✏️ 버튼으로 화면 문구 바로 수정 |

- 대진표 **시뮬레이션** 버튼은 관리자 로그인 상태에서만 보이며, 실제 Matches 데이터는 바꾸지 않습니다.
- 디자인: **CAP89 하우스 스타일**(파스텔 배경, 유리 카드, 파란 기본색, 제목 둘째 줄 그라데이션, Pretendard) + **Lucian UX/UI Prompt** 요소(#048 탭, #256, #416 상단 메뉴 젤리 탭, #080 첫 로딩 궤도 스피너), `--ux-*` 토큰은 CAP89 색으로 매핑되어 있습니다. 스타일 덮어쓰기는 `index.html`의 `CAP89 house style` 블록에 있습니다.

---

## 3. DB (구글 시트)

| 시트 | 열 |
|---|---|
| **Settings** | `item` · `value` · `description` (키-값) |
| **Players** | id, name, phone, handicap, club, status(대기/승인/취소), createdAt, nickname, consentAt, consentVersion, paymentStatus(완료/미완료), depositorName, plannedPaymentDate |
| **Matches** | id, round, slot, player1, player2, score1, score2, winner, updatedAt, innings1, innings2, highRun1, highRun2, highRunFirst |
| **Notices** | id, title, body, visible(TRUE/FALSE), createdAt |

- 선수 ID는 `Player01`, `Player02` … 순서로만 발급하고, 지운 번호는 다시 쓰지 않습니다(스크립트 속성 `LAST_PLAYER_NUMBER`).
- 공개 화면에는 **승인된 선수의 이름(닉네임)·핸디·클럽만** 나갑니다. 전화번호는 관리자 화면에서만 보입니다.
- `백업_…_20261207` 시트: 2026-12-07 정리 작업 전 원본입니다. 대회가 끝나면 지워도 됩니다.

### 주요 Settings 키
| 키 | 쓰이는 곳 |
|---|---|
| `appName` | 브라우저 탭 제목, 하단 문구 |
| `appNameLine1` / `appNameLine2` | 상단 바 대회명 두 줄 |
| `heroTitleLine1` / `heroTitleLine2` | 홈 큰 제목 (둘째 줄은 그라데이션) |
| `title` / `subTitle` | 대진표 제목, 보조 문구 |
| `heroBadge`, `intro`, `noticeBanner` | 홈 상단 문구 |
| `date`, `time`, `venue`, `address`, `phone` | 대회 일시·장소 |
| `prizeTotal`, `prizeDetail`, `entryFee`, `capacity`, `deadline`, `registrationOpen` | 상금·참가비·정원·마감 |
| `rules`, `eligibility`, `specialAwardTitle`, `specialAwardRules` | 대회 안내 탭 |
| `bankName`, `bankAccount`, `accountHolder`, `paymentNotice` | 입금 안내 |
| `privacy*` | 개인정보 수집·이용 안내 |
| `posterUrl` | 포스터 이미지(드라이브 썸네일 주소. 화면에는 800px로 줄여 표시) |
| `adminSmsPhone`, `applicationGuide*` | 신청 수정 요청 문자, 신청 안내 모달 |
| `adminPassword`, `userPassword` | **해시값**으로 저장 (아래 4번 참고) |

> 대회명을 바꿀 때는 `appName`, `appNameLine1·2`, `heroTitleLine1·2`, `title`을 함께 바꿔야 상단 바와 본문이 일치합니다. 관리자 화면의 ✏️ 버튼으로 바꾸는 것이 가장 쉽습니다.

---

## 4. 관리자 로그인과 비밀번호

- 역할 두 가지: `admin`(총괄 관리자, 비밀번호 변경 가능), `user`(운영진).
- 비밀번호는 시트에 평문이 아니라 `sha256$소금$해시` 형태로 저장됩니다.
- 로그인 토큰은 6시간 유지되고, 비밀번호가 바뀌면 기존 토큰은 자동으로 무효가 됩니다. 로그인 실패 시 0.8초 지연이 있습니다.
- **비밀번호 바꾸는 법**
  1. 관리자 화면의 비밀번호 변경(8자 이상) 또는 전체 설정에서 바꾸면 서버가 자동으로 해시해 저장합니다.
  2. 시트에 직접 넣어야 할 때는 평문을 넣어도 로그인은 되지만(예전 방식 호환) 노출되므로 권장하지 않습니다. 해시는 Python으로 만들 수 있습니다.
     ```python
     import hashlib, secrets
     salt = secrets.token_hex(8)
     print('sha256$' + salt + '$' + hashlib.sha256((salt + ':' + '새비밀번호').encode()).hexdigest())
     ```
- 시트 공유 범위는 **운영진만**으로 유지하세요. 참가자 전화번호가 들어 있습니다.

---

## 5. 서버 함수 (Code.gs)

| 공개 | 관리자 (토큰 필요) |
|---|---|
| `getPublic`, `register`, `login`, `logout`, `findMyApplication`, `updateMyApplication`(참가자 본인 수정: 닉네임+전화번호 확인, 10분에 8회 실패 시 잠금, 접수 마감·대진표 확정 후 불가) | `getAdmin`, `saveSettings`, `changePassword`, `upsertPlayer`, `removePlayer`, `upsertNotice`, `removeNotice`, `generateBracket`, `resetBracket`, `saveMatch` |

### 성능·안정성 장치 (2026-12-07 적용)
- **공개 데이터 캐시**: `getPublic` 결과를 `CacheService`에 5분 저장. 저장·삭제(`withLock_`)가 끝나거나 시트를 직접 수정(`onEdit`)하면 즉시 지워집니다.
- **브라우저 스냅샷**: 프론트가 마지막 공개 데이터를 `localStorage`(`vision:public:v1`, 24시간)에 저장해 두고, 재방문 시 먼저 보여 준 뒤 최신 데이터로 교체합니다.
- **실행 내 재사용**: `database_()`, `sheet_()`, `readSettings_()`는 한 요청 안에서 결과를 기억합니다(`writeSettings_` 후 설정 캐시 초기화).
- **열 구조 확인 1회**: `ensureSchema_()`가 업그레이드 확인을 한 번만 하고 스크립트 속성 `SCHEMA_VERSION=3`에 기록합니다. 열을 새로 추가하면 `SCHEMA_VERSION_` 값을 올리세요.
- **잠금**: 모든 쓰기 작업은 `withLock_`(최대 30초 대기) 안에서 실행됩니다.
- **수식 주입 방지**: `safeCell_`이 `= + - @`로 시작하는 입력 앞에 `'`를 붙입니다.

### 대진표 배정 규칙 (`generateBracket`)
- 승인된 선수 2~32명. 같은 핸디끼리는 무작위로 섞은 뒤 **핸디가 높은 순서로 시드 1~16**을 정합니다.
- 시드는 표준 16강 배치 순서 `[1,16,8,9,4,13,5,12,2,15,7,10,3,14,6,11]`로 1회전 경기의 첫 자리에 들어가, 상위 시드끼리 초반에 만나지 않습니다.
- 17번째 이후 선수는 낮은 시드 경기부터 채우고, 남는 자리는 `BYE_n`(부전승)입니다. 인원이 32명보다 적으면 상위 시드가 부전승을 받습니다.
- 4강 패자끼리 3·4위 결정전(round 6)이 자동 편성됩니다.

---

## 6. 배포 방법

### 프론트엔드
```sh
git add index.html && git commit -m "변경 내용" && git push origin main
```
GitHub Pages가 1~2분 안에 반영합니다(캐시 최대 10분). 강력 새로고침으로 확인하세요.

### 백엔드 (Apps Script)
1. 구글 시트 → 확장 프로그램 → Apps Script → `Code.gs` 수정 후 저장
2. **배포 → 배포 관리 → 활성 배포 ✏️ → 버전: 새 버전 → 배포**
   - 새 배포를 만들면 URL이 바뀌므로, 반드시 **기존 배포를 편집**하세요. (URL이 바뀌면 `index.html`의 `GAS_WEBAPP_URL`도 바꿔야 합니다.)
3. 웹앱 설정: 실행 사용자 = 나, 액세스 = 모든 사용자

---

## 7. 대회 전 점검표

- [ ] 실제 참가자만 남았는지 (Players)
- [ ] 입금 계좌 `bankName`·`bankAccount`·`accountHolder`가 실제 값인지 (현재 자리표시자)
- [ ] `prizeDetail`의 `00만원` 자리표시자 채우기
- [ ] `privacyOfficer` 실제 이름 입력
- [ ] 접수 마감 후 승인 → 대진표 추첨 배정 → 대진표 화면 확인
- [ ] 대회 종료 후 개인정보 보관 기간(`privacyRetention`)에 맞춰 Players 전화번호 삭제

---

## 8. 변경 기록

| 날짜 | 내용 |
|---|---|
| 2026-12-07 (2) | 상단 메뉴 아이콘 알약 탭+슬라이드 표시, 대회 안내 카드형 리디자인, 대진표·경기 결과 밝은 톤 통일 및 20초 자동 갱신, 홈 QR 코드, 로고 클릭 시 홈, 참가자 본인 신청 수정(GAS 배포 버전 40) |
| 2026-12-07 | 상단 메뉴를 Lucian #416 젤리 탭으로 교체(모바일 가로 스크롤), 첫 로딩 화면을 Lucian #080 궤도 스피너 + 차오르는 진행 막대로 교체 / 테스트 참가자 31명·테스트 공지 2건 삭제(백업 시트 보관), 공지 오타 수정 / 대회명 통일, 미사용 설정 키(`subtitle`, `organizerSms`, `awardPolicyTitle`, `awardPolicyBody`) 정리 / 비밀번호 해시 저장 / 공개 데이터 캐시·실행 내 재사용·열 구조 확인 1회로 속도 개선 / 핸디 시드 대진 배정 / GAS 단독 주소 접속 시 vision.cap89.com 안내 / 프론트: 브라우저 스냅샷, 포스터 우선 로딩, Noto Sans 웹폰트 제거(Pretendard 사용), CAP89 스타일·Lucian 토큰 정리, README 추가 |
| 2026-10 | 최초 구축 (Lucian #048 탭, #256, CAP89 색상, 32강 대진표, 시상 통계) |

---

### 라이선스 표기
Lucian UX/UI Prompt 요소는 MIT License (c) 2026 Seokwoooo — https://lucianlabs.dev/uxui-prompt/ . 각 요소 첫 줄의 라이선스 주석을 지우지 마세요.
