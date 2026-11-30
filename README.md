# UXPRESSO — 메가MGC커피 키오스크 UX/UI 개선

> 고민하는 시간을 줄이고, 선택의 확신을 높이다.
> 주문을 서두르게 만드는 키오스크가 아니라, 짧은 시간 안에도 만족스러운 선택을 할 수 있도록 돕는 키오스크.

피크타임 대기열 속 고객의 **심리적·인지적 부담**을 줄이기 위한 세로형(1080×1920) 키오스크 인터랙티브 프로토타입입니다.
메가MGC커피의 공식 프로젝트가 아닌 **비공식 UX/UI 개선 프로젝트**이며, 메뉴·가격·설명은 모두 테스트 데이터입니다.

팀: **UXPRESSO**

## 시연

- 배포 사이트: https://hk06-uxpresso.onrender.com/ (음성 주문은 브라우저에서 마이크 권한을 허용해야 합니다)

## 실행 방법

### 1. 준비

- **Node.js 20 이상**이 필요합니다. 버전 확인: `node -v`
  - `.env` 파일을 읽어 실행하는 방법(아래 3-2)은 **Node.js 20.6 이상**에서 됩니다.
- 저장소를 받은 뒤 의존성을 설치합니다. 음성 주문에 쓰는 `ws`, `@google/genai` 두 가지가 설치됩니다.

```bash
git clone https://github.com/tpfls4747/HK06_UXPRESSO.git
```

```bash
cd HK06_UXPRESSO
```

```bash
npm install
```

### 2. 터치 주문만 실행하기 (API 키 없이)

```bash
npm start
```

http://localhost:3000 에 접속하면 키오스크 v6 화면(`/v6/index.html`)이 열립니다.

**API 키가 없어도 터치 주문 전체(메뉴 → 옵션 → 주문서 → 결제 → 완료)는 그대로 됩니다.** 이때 "음성으로 주문하기"를 누르면 서버가 `MISSING_API_KEY`를 보내고, 화면에 "지금은 음성 주문을 쓸 수 없어요. 화면에서 눌러 주문해 주세요."가 나옵니다. 오류가 아니라 키가 없을 때의 정상 동작이며, 담은 메뉴는 그대로 남습니다.

### 3. 음성 주문까지 실행하기 (Gemini API 키 필요)

#### 3-1. Gemini API 키 발급

1. [Google AI Studio](https://aistudio.google.com/apikey)에 Google 계정으로 로그인합니다.
2. **Create API key**(API 키 만들기)를 눌러 키를 만들고 복사합니다.
3. 사용량과 요금은 Google AI Studio 계정의 결제 설정과 요금제를 따릅니다. 크레딧이 없으면 음성 주문이 연결되지 않습니다(아래 [문제 해결](#음성-주문-문제-해결)).

> **API 키는 비밀번호처럼 다뤄 주세요.** README, 코드, 이슈, 채팅, 커밋 어디에도 실제 키를 넣지 마세요. 키는 서버에서만 쓰이고 브라우저로는 보내지 않습니다.

#### 3-2. 키를 넣고 실행

서버는 `GEMINI_API_KEY` 환경변수에서 키를 읽습니다(`GOOGLE_API_KEY`도 인식). 아래 방법 중 하나를 고르세요. `<발급받은 키>` 자리에 실제 키를 넣습니다.

**macOS · Linux (터미널)**

```bash
GEMINI_API_KEY="<발급받은 키>" npm start
```

**Windows PowerShell**

```powershell
$env:GEMINI_API_KEY="<발급받은 키>"; npm start
```

PowerShell에서 설정한 값은 그 창을 닫으면 사라집니다. 새 창에서는 다시 설정해 주세요.

**`.env` 파일 사용 (macOS · Windows 공통, Node.js 20.6 이상)**

1. `.env.example`을 복사해 `.env` 파일을 만듭니다.
   - macOS: `cp .env.example .env`
   - Windows PowerShell: `Copy-Item .env.example .env`
2. `.env`를 열어 `GEMINI_API_KEY=` 뒤에 키를 넣습니다.
3. **`npm start`가 아니라** 아래 명령으로 실행합니다.

```bash
node --env-file=.env server.js
```

> **주의:** 이 서버는 `.env` 파일을 자동으로 읽지 않습니다. `.env`를 만들어도 `npm start`로 실행하면 키가 없는 상태로 열립니다. `.env`는 `.gitignore`에 들어 있어 GitHub에 올라가지 않지만, 올리기 전에 `git status`에 `.env`가 보이지 않는지 확인해 주세요. `.env.example`에는 이름만 두고 값은 비워 둡니다.

#### 3-3. 키가 적용됐는지 확인

서버를 켠 상태에서 http://localhost:3000/api/live/health 를 열어 봅니다.

| 항목 | 정상 값 | 아닐 때 |
|---|---|---|
| `keyConfigured` | `true` | 키가 서버에 전달되지 않았습니다. 3-2를 다시 확인해 주세요 |
| `modelStatus.supportsLive` | `true` | 키 권한이나 모델 이름을 확인해 주세요 |

`keyConfigured: true`는 키가 **입력됐다**는 뜻이고, 키가 유효한지는 실제로 음성 주문을 시작해야 알 수 있습니다.

### 4. 그 밖의 주소

| 주소 | 내용 |
|---|---|
| `/` | 키오스크 v6 (현행, `/v6/index.html`과 같은 화면을 리디렉트 없이 표시. `?demo=`·`?debug=`가 붙으면 이전 프로토타입) |
| `/api/live/health` | 음성 주문 상태 확인 (키 설정 여부, 모델 상태) |
| `/index.html` | 이전 키오스크 프로토타입 |
| `/?debug=1` | 이전 프로토타입: 터치 수·경과 시간·도움 호출 횟수 표시 (사용성 테스트 기록용) |
| `/screens.html` | 이전 프로토타입 시안 보드 — 핵심 화면 14장 (누르면 해당 상태가 열림) |
| `/?demo=이름` | 이전 프로토타입의 특정 화면 바로 열기: `start` `pre` `menu` `filter` `mode` `detail` `cart` `confirm` `pay-coupon` `pay-unusable` `pay-fail` `pay-pending` `done` `help` |
| `/kit.html` | UXPRESSO Kiosk UI Kit — 버튼 6종 × 4상태 |

### 5. 환경변수 전체

| 이름 | 필수 | 설명 |
|---|---|---|
| `GEMINI_API_KEY` | 음성 주문 시 | Gemini API 키. 서버에만 저장 |
| `PORT` | 선택 | 서버 포트 (기본 3000) |
| `GEMINI_LIVE_MODEL` | 선택 | 모델 이름 (기본 `gemini-3.8-live`) |
| `GEMINI_LIVE_VOICE` | 선택 | 목소리 (기본 `Kore`) |
| `LIVE_ENABLED` | 선택 | `false`면 음성 주문을 끕니다 (터치 주문만) |
| `LIVE_ALLOWED_ORIGINS` · `LIVE_MAX_SESSIONS` · `LIVE_MAX_PER_IP` · `LIVE_SESSIONS_PER_HOUR` · `LIVE_MAX_SECONDS` · `LIVE_IDLE_SECONDS` | 선택 | 접속 보호 한도 (기본값은 [`.env.example`](.env.example) 주석 참고) |

## 음성 주문 (Gemini Live)

PRD v3의 **선택 기능**으로, Google Gemini Live에 실제로 연결된 실시간 음성 주문입니다. 터치만으로도 전체 주문이 됩니다.

- "아이스 아메리카노 두 잔"처럼 말하면 **서버가 메뉴 데이터로 먼저 확인**한 뒤 화면 장바구니에 담습니다. 없는 메뉴·온도·옵션, 한 줄 9잔 초과는 담지 않고 이유를 말합니다.
- AI는 **실제 장바구니에 담긴 결과를 받은 뒤에만** 말합니다. 음성으로 담은 것과 터치로 담은 것은 같은 장바구니입니다.
- 주문 취소는 AI가 지우지 않고 화면의 확인 창을 띄웁니다.
- **결제·쿠폰·적립은 음성으로 하지 않습니다.** 주문서 화면부터 마이크가 꺼집니다.
- 한국어·영어·중국어·일본어로 대화할 수 있고, 화면 글자는 한국어로 유지됩니다.
- 음성 입력창(텍스트 입력)이나 모의 입력 버튼은 없습니다.

구조, 배포 설정, 로그로 원인 구분하는 법: [docs/ai-integration.md](docs/ai-integration.md)

### 음성 주문 문제 해결

| 화면 안내 | 원인 | 해결 방법 |
|---|---|---|
| "지금은 음성 주문을 쓸 수 없어요." | 키가 없음(`MISSING_API_KEY`), 키가 잘못됨·권한 없음(`AUTH`), 모델 문제 | `/api/live/health`에서 `keyConfigured`를 확인하고 3-2대로 키를 넣어 다시 실행합니다. 키가 맞다면 Google AI Studio에서 키 상태를 확인합니다 |
| "음성 주문을 지금은 이용할 수 없어요." (다시 말하기 버튼 없음) | **Gemini 크레딧 소진**(`BILLING`) | 다시 시도해도 해결되지 않습니다. Google AI Studio 결제 설정에서 크레딧·결제 수단을 확인합니다. 그동안 터치로 주문할 수 있습니다 |
| "음성 주문이 많이 몰려 있어요." | 사용량 한도(`QUOTA`) | 잠시 후 다시 시도합니다 |
| "음성 연결이 끊겼어요." | 네트워크·WebSocket 끊김(`SOCKET`) | "다시 말하기"를 누릅니다. 회사·학교 네트워크라면 WebSocket이 막혀 있는지 확인합니다 |
| "마이크를 쓸 수 없어요." | 브라우저 마이크 권한 거부 | 주소창의 권한 설정에서 마이크를 허용합니다. 마이크는 `localhost` 또는 HTTPS 주소에서만 동작합니다 |

모든 경우에 담은 메뉴는 그대로 남고, "화면에서 선택하기"로 터치 주문을 이어갈 수 있습니다. 서버 로그와 브라우저 진단으로 더 자세히 구분하는 방법은 [docs/ai-integration.md](docs/ai-integration.md#음성이-안-들릴-때-render에서-구분하는-법)에 있습니다.

### 테스트 (API 키 불필요)

```bash
npm test
```

가짜 Gemini Live로 서버 85개 항목을 확인합니다. 실제 Gemini 응답 품질과 실제 마이크로 하는 음성 주문은 자동 테스트로 확인하지 않았습니다.

## 디자인 전략

- **SEE** 한눈에 발견하다 — 주요 메뉴, 카테고리, 취향 필터, 이미지 중심 메뉴 카드
- **UNDERSTAND** 직관적으로 이해하다 — 행동·결과가 보이는 버튼 문구, 쉬운 옵션 설명
- **DECIDE** 확신을 가지고 선택하다 — 언제든 수정 가능, 주문 확인 전 전체 내역 제공

## 화면과 흐름

> 아래는 **이전 프로토타입(`/index.html`)** 기준 설명입니다. 현행 키오스크 v6는 시작(돌아가는 8개 메뉴·음성으로 주문하기) → 메뉴 → 상세·옵션 → 주문서(매장/포장) → 할인·적립 + 결제 수단 → 결제 처리 → 완료(주문번호·영수증) 순서입니다. 쿠폰 입력은 v6에 없습니다.

주문 방식 선택 → 메뉴 탐색 → 메뉴 상세·옵션 → 장바구니 → 주문 확인 → 쿠폰·결제 → 주문 완료

- **주문 시작** "어디에서 드시나요?" — 매장에서 먹기 / 포장하기를 동일한 크기·위계로 제시 (아이콘 + 텍스트 + 설명). 이후 모든 화면에서 "바꾸기"로 변경 가능
- **메뉴 탐색** 주요 메뉴 바로 선택, 전체 카테고리, 취향 필터(커피가 들어간/들어가지 않은 음료, 달콤한, 상큼한, 부드러운, 깔끔한), 하단 고정 장바구니·총액
- **메뉴 카드** 이미지·이름·한 줄 설명·핵심 특징·가격
- **메뉴 상세·옵션** 온도(따뜻하게/차갑게), 커피를 더 진하게(샷), 더 달콤하게(시럽) 등. 필수/선택 구분, 추가 금액 실시간 반영, 선택 가능한 옵션만 활성화
- **장바구니** 수량 변경, 옵션 수정, 메뉴 삭제, 주문 방식 변경, 전체 주문 취소(확인 절차)
- **주문 확인** 주문 방식·메뉴·옵션·수량·금액 확인, `주문 수정`으로 장바구니 복귀
- **주문 완료** 주문번호, 수령 안내, 일정 시간 뒤 시작 화면 복귀 (카운트다운 표시 없음)
- **쿠폰·결제 수단 미리 확인 (선택)** 시작 화면의 보조 버튼. 쿠폰 번호로 사용 가능 여부 확인, 쿠폰 종류별 조건·사용 방법, 사용 가능/불가 결제 수단 안내. 건너뛰어도 주문 단계는 늘지 않음
- **결제** 주문 금액 / 쿠폰 할인 / 최종 결제 금액을 한눈에 표시. 쿠폰 적용(성공·불가·확인 불가), 결제 수단 그룹별 선택(지원되는 수단만 활성화, 불가 사유·대체 방법 표시), 선택한 수단의 사용 방법 안내, `N원 결제하기`
- **결제 오류 복구** 실패 시 원인·해결 방법 안내 + 같은 방법 재시도 / 다른 결제 수단 / 주문 수정 / 직원 도움 요청. 장바구니와 쿠폰은 유지
- **결제 승인 확인 중** 자동 확인(폴링) + 수동 확인. 같은 주문 키로는 두 번 결제되지 않음(중복 결제 방지)
- **주문 도움** 모든 주요 화면에서 현재 단계 기준 도움말 제공. 닫으면 기존 주문 상태 그대로 복귀. 직원 도움 요청 버튼 포함

공통 원칙: 재촉 문구·대기 인원 표시 없음, 필터·카테고리 모두 강제하지 않음, 이전 화면으로 돌아가도 주문 내용 유지, 선택 상태는 색상 + 체크 + 테두리로 표현.

## API

음성 주문(서버 ↔ Gemini Live):

| Method | Endpoint | 설명 |
|---|---|---|
| WebSocket | `/api/live` | 음성 주문 연결. 키가 없으면 `MISSING_API_KEY`를 보내고 닫힘 |
| GET | `/api/live/health` | 음성 주문 상태 (`keyConfigured`, `modelStatus` 등). 키 값은 응답에 포함되지 않음 |

메뉴·쿠폰·결제 API:

자체 테스트 API이며 메가MGC커피의 공식 API가 아닙니다.

| Method | Endpoint | 설명 |
|---|---|---|
| GET | `/api/menus` | 전체 메뉴 |
| GET | `/api/menus?tags=달콤한,커피` | 태그 조건을 모두 만족하는 메뉴 |
| GET | `/api/menus/:id` | 메뉴 상세 (옵션·옵션별 추가 금액 포함) |
| GET | `/api/categories` | 카테고리 |

쿠폰·결제 모의 API (실제 쿠폰·결제 시스템과 연결되지 않음):

| Method | Endpoint | 설명 |
|---|---|---|
| GET | `/api/coupons` | 쿠폰 종류(사용 조건·방법·키오스크 사용 가능 여부·제한 사유·대체 방법) |
| POST | `/api/coupons/apply` | `{code, items?}` 쿠폰 확인·적용. `ok` / `unusable` / `unknown`. `items`가 없으면 사용 가능 여부만 확인 |
| GET | `/api/payment-methods` | 결제 수단(지원 여부·사용 방법·불가 사유) |
| POST | `/api/pay` | `{method, amount, key, attempt}` 모의 결제. `approved` / `pending` / `failed`. 같은 `key`는 중복 결제되지 않음 |
| GET | `/api/pay/:txId` | 승인 확인 중 결제의 상태 조회 |

테스트용 쿠폰 번호: `WELCOME10`(10%·5,000원 이상), `DRINK1000`(1,000원·3,000원 이상), `FREEAMERICANO`(교환권), `GIFT5000`(금액권), `APP-ONLY`(앱 전용 → 불가), `OLD2024`(만료 → 불가), 그 외 번호(확인 불가 → 직원 확인).
결제 시나리오: 신용·체크카드 = 즉시 승인, 카카오페이 = 승인 확인 중(약 3초 뒤 승인), 네이버페이 = 첫 시도 실패 후 재시도 승인, 그 밖의 간편결제·상품권 = 즉시 승인(모의), 현금 = 사용 불가.

API 호출이 실패하면 `data/menus.json` 기본 데이터로 자동 전환되어 주문을 이어갈 수 있습니다.
영양·알레르기 정보는 확인된 공식 정보가 없어 "확인되지 않았어요"로 표시합니다.

## 문서

[`docs/index.md`](docs/index.md)에서 요구사항 요약, 디자인 시스템, API 문서를 볼 수 있고, Claude Code 작업 가이드는 [`CLAUDE.md`](CLAUDE.md)에 있습니다. 팀원이 자료를 올리는 위치와 브랜치 규칙은 [`CONTRIBUTING.md`](CONTRIBUTING.md)를 보세요. 디자인 시안은 [Figma 파일](https://www.figma.com/design/RPhFB3P8rftlJ1k0E9QmA7/UXPRESSO--%EC%9C%A0%EC%97%91%EC%8A%A4%ED%94%84%EB%A0%88%EC%86%8C-%ED%8C%80---%EC%B9%B4%ED%8E%98-%ED%82%A4%EC%98%A4%EC%8A%A4%ED%81%AC-%EA%B0%9C%EC%84%A0?node-id=0-1)에서 볼 수 있습니다.

디자인 시스템(2차, 모바일 앱 레퍼런스 기반)은 [`docs/design-system/`](docs/design-system/README.md)에 있습니다. 토큰: [`tokens.json`](docs/design-system/tokens.json), [`tokens.css`](docs/design-system/tokens.css).

## 구조

```
server.js            정적 파일 + 메뉴·모의 결제 API + 음성 주문 WebSocket(/api/live)
lib/live-kiosk.js    Gemini Live 연결, 메뉴 검증, 주문 도구
lib/live-guard.js    음성 접속 보호 (Origin·동시 접속·시간 제한)
lib/catalog.js       음성 주문 검증용 메뉴 목록 (public/v6/menu-data.json 기준)
public/v6/           키오스크 v6 (현행, / 주소로 열림)
public/v6/live-adapter.js  음성 주문을 v6 장바구니·화면 이동으로 연결
public/live-client.js      브라우저 음성 엔진 (마이크·재생·WebSocket)
public/index.html · app.js · style.css  이전 키오스크 프로토타입
public/kit.html      버튼 UI Kit
public/screens.html  이전 프로토타입 시안 보드 (iframe으로 ?demo= 화면 모음)
data/                테스트 데이터 (메뉴·쿠폰·결제, ai/)
scripts/             테스트 (npm test, 브라우저 E2E)
.env.example         환경변수 이름 목록 (값은 비워 둠, 자동으로 읽지 않음)
docs/                요구사항·디자인 시스템·API·음성 주문 문서, 리서치, 회의록, 발표 자료
CONTRIBUTING.md      자료 올리는 위치·브랜치 규칙
CLAUDE.md            Claude Code 작업 가이드
```

매장별로 조정할 값: v6는 `public/v6/app.js` 상단의 `IDLE_MS`(미사용 판단 시간)·`GRACE_S`(종료 안내 유예), 이전 프로토타입은 `public/app.js` 상단의 `PICKUP_TEXT`(수령 안내 문구)·`RETURN_MS`(자동 복귀 시간)입니다.

## 디자인 시스템 (UXPRESSO — Kiosk UI Kit)

브랜드 컬러(노랑·검정·흰색)를 유지한 비공식 개선 시스템입니다. 버튼은 Primary / Secondary / Selection / Navigation / Help / Destructive 6종이며 Default·Pressed·Selected·Disabled 상태를 `/kit.html`에서 확인할 수 있습니다. 터치 영역은 최소 88px, 본문 32px, 핵심 텍스트 대비는 4.5:1 이상을 목표로 합니다.

## 한계

- 메뉴 이미지는 실제 제품 사진이 아닌 컵 일러스트이고, 가격·설명은 예시입니다.
- 기존 키오스크(AS-IS) 재현 화면, UI Audit, 사용성 테스트 결과는 포함하지 않았습니다.
- 챗봇형 자연어 검색·AI 질의응답은 넣지 않았습니다. PRD v3에 따라 **음성 주문(Gemini Live 실시간 연결)** 을 선택 기능으로 넣었습니다. 결제·쿠폰·적립은 항상 직접 터치합니다. 실제 Gemini 응답 품질과 실제 마이크 환경은 자동 테스트로 검증하지 않았습니다. 범위: [docs/prd-v3-summary.md](docs/prd-v3-summary.md) · 구조: [docs/ai-integration.md](docs/ai-integration.md)
- 쿠폰·결제는 모두 모의이며, 쿠폰 번호는 화면의 안내 문구에 있는 테스트 번호만 동작합니다.
- 사전 주문 수령 플로우는 없습니다. '픽업하기'는 실제 포장 기능으로 가정해 **포장하기**로 표기했습니다.

저장소: https://github.com/forethinkfi/HK06_UXPRESSO
