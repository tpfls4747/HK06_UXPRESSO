# 분석 이벤트 (GTM dataLayer)

> **비공식 프로토타입.** 메뉴·가격·주문은 시연용 테스트 데이터다. 실제 매출·주문 데이터가 아니다.

키오스크 v6(`public/v6/index.html`)에 Google Tag Manager(`GTM-NGWMQ3RD`)가 들어 있다. 클릭만으로는 무엇을 담았는지·결제가 끝났는지 알 수 없어서, 앱이 **성공한 순간에만** `window.dataLayer.push()`로 알린다. 실패·취소·한도 초과로 아무것도 바뀌지 않았으면 보내지 않는다.

코드 위치: `public/v6/app.js`의 `track()`(정의), `add()`(담기), `pay()`(결제 승인), `beginOrder()`·`reset()`(주문 시작·종료), `armIdle()`(무조작 안내).

## 측정 지표

| 지표 | 계산 |
|---|---|
| 주문 완료율 | `order_complete` ÷ `order_start` |
| 메뉴 탐색 성공률 | `first_add_to_cart` ÷ `order_start` |
| 주문 이탈률 | `order_abandon` ÷ `order_start` (`last_step`으로 이탈 단계 구분) |
| 주문 소요 시간 | `order_complete`의 `order_duration_sec` 중앙값 |
| 결제까지 터치 수 | `order_complete`의 `tap_count` 평균·중앙값 |
| 시간 연장 버튼 사용률 | `timeout_extend` ÷ `order_start` |
| 종료 안내 후 계속 주문 비율 | `timeout_continue` ÷ `timeout_warning` |

- **주문 세션**은 시작 화면에서 처음 누른 순간(카테고리·가운데 메뉴·음성 주문 버튼)부터 결제 승인 또는 주문 종료까지다. GA4 세션과 다르다.
- 키오스크는 기기 한 대를 여러 손님이 쓰므로 GA4의 사용자 수·세션 수는 의미가 없다. 이벤트 수로 계산한다.
- 터치 수는 주문 세션 동안 키오스크 화면(`#stage`)을 누른 횟수다. 버튼이 아닌 곳을 누른 것도 포함한다.

## 이벤트

### `add_to_cart` — 장바구니에 메뉴를 담았을 때

| 키 | 뜻 | 값 예 |
|---|---|---|
| `event` | 이벤트 이름 | `add_to_cart` |
| `menu_id` | 메뉴 ID (`public/v6/menu-data.json`) | `d006` |
| `menu_name` | 메뉴 이름 | `헛개리카노` |
| `temp` | 온도 (온도 없는 메뉴는 빈 값) | `HOT`, `ICE`, `` |
| `qty` | **이번에 실제로 담긴** 잔 수 (줄당 9잔 한도 반영) | `2` |
| `value` | 이번에 담긴 금액(원) = 옵션 포함 단가 × `qty` | `5000` |
| `via` | 담은 방법 | `touch`, `voice` |

- 같은 메뉴가 이미 9잔이라 더 담기지 않으면 보내지 않는다.
- 음성(Gemini Live)으로 담거나 음성 확인 패널의 "담기"로 담으면 `voice`, 옵션 화면의 담기 버튼은 `touch`.

### `order_complete` — 결제가 승인됐을 때

| 키 | 뜻 | 값 예 |
|---|---|---|
| `event` | 이벤트 이름 | `order_complete` |
| `order_no` | 주문 완료 화면의 주문번호 | `A-127` |
| `method` | 결제 수단 ID (`data/payments.json`) | `card` |
| `order_type` | 주문 방식 | `매장에서 먹기`, `포장하기` |
| `items` | 총 잔 수 | `9` |
| `value` | 결제 금액(원) | `36000` |

| `order_duration_sec` | 주문 시작부터 결제 승인까지 걸린 시간(초) | `74` |
| `tap_count` | 주문 시작부터 결제 승인까지 화면을 누른 횟수 | `18` |

- 모의 결제 API가 `approved`를 돌려준 뒤에만 보낸다. 실패·결과 불명은 보내지 않는다.

### `order_start` — 주문을 시작했을 때

시작 화면에서 카테고리, 가운데 메뉴, 음성으로 주문하기 중 하나를 처음 누를 때 한 번. 매개변수 없음.

### `first_add_to_cart` — 주문에서 처음 메뉴를 담았을 때

주문 세션마다 한 번만 보낸다(이후 담기는 `add_to_cart`만). 매개변수 없음.

### `order_abandon` — 결제 전에 주문이 끝났을 때

처음으로 → 주문 종료하기, 종료 안내에서 주문 종료하기, 안내 후 시간이 다 되어 초기화된 경우. 결제 승인 뒤 완료 화면에서 돌아가는 것은 보내지 않는다.

| 키 | 뜻 | 값 예 |
|---|---|---|
| `last_step` | 종료 직전 화면 | `menu`, `opt`, `review`, `pay` |
| `order_duration_sec` | 주문 시작부터 종료까지 시간(초) | `95` |
| `tap_count` | 주문 시작부터 종료까지 터치 수 | `12` |

### `timeout_warning` · `timeout_continue` · `timeout_extend` — 무조작 안내와 시간 연장

| 이벤트 | 언제 | 매개변수 |
|---|---|---|
| `timeout_warning` | 2분 무조작으로 종료 안내 대화상자가 떴을 때 | `last_step` |
| `timeout_continue` | 종료 안내에서 계속 주문하기를 눌렀을 때 | 없음 |
| `timeout_extend` | 메뉴 화면 장바구니의 시간 연장 버튼을 눌렀을 때 | 없음 |

## GTM 설정 (GA4로 보내기)

1. **변수**: 변수 → 사용자 정의 변수 → 새로 만들기 → *데이터 영역 변수*. 위 표의 키마다 하나씩(예: 이름 `DLV - menu_name`, 데이터 영역 변수 이름 `menu_name`).
2. **트리거**: 트리거 → 새로 만들기 → *맞춤 이벤트*. 이벤트 이름 `add_to_cart` (같은 방법으로 `order_complete`).
3. **태그**: 태그 → 새로 만들기 → *Google 애널리틱스: GA4 이벤트*. 측정 ID(`G-…`), 이벤트 이름 `add_to_cart`, 이벤트 매개변수에 `menu_name` = `{{DLV - menu_name}}` 등을 넣고 2의 트리거를 연결.
4. **확인**: 미리보기(Preview)로 사이트를 열고 메뉴를 담아 Tag Assistant 왼쪽 목록에 `add_to_cart`가 뜨는지, 태그가 *Fired*인지 본다.
5. **게시**: 제출 → 게시. 게시 전에는 미리보기에서만 동작한다.

## 한 번에 가져오기 (GTM 컨테이너 파일)

위 1~3을 손으로 만드는 대신 [`gtm/uxpresso-gtm-container.json`](gtm/uxpresso-gtm-container.json)을 가져올 수 있다. 태그 4개(Google 태그, GA4 이벤트 `add_to_cart`·`order_complete`·키오스크 퍼널), 트리거 3개, 변수 14개(GA4 측정 ID 상수 `G-2K14QRRLKN` + 데이터 영역 변수 13개)가 들어 있다. 키오스크 퍼널 태그는 정규식 트리거(`order_start|first_add_to_cart|order_abandon|timeout_warning|timeout_extend|timeout_continue`) 하나로 받아 이벤트 이름을 `{{Event}}` 그대로 GA4에 보낸다. GA4 이벤트에는 `currency: KRW`를 함께 보낸다.

1. GTM → 관리 → **컨테이너 가져오기** → 파일 선택 → 작업공간 **기존**(현재 작업공간) → **덮어쓰기** → 확인. 덮어쓰기는 작업공간의 기존 태그·트리거·변수를 지운다(이전에 게시한 버전은 버전 기록에 남는다).
2. 미리보기로 확인 → 제출 → 게시.
3. GA4 보고서에서 `menu_name`·`via`·`last_step` 등을 보려면 GA4 → 관리 → **맞춤 정의**에서 이벤트 범위 맞춤 측정기준으로 등록한다(등록 전 데이터는 소급되지 않는다).
   `order_duration_sec`·`tap_count`는 숫자라서 **맞춤 측정항목**(단위: 초 / 표준)으로 등록한다.
