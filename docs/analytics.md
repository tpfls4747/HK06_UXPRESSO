# 분석 이벤트 (GTM dataLayer)

> **비공식 프로토타입.** 메뉴·가격·주문은 시연용 테스트 데이터다. 실제 매출·주문 데이터가 아니다.

키오스크 v6(`public/v6/index.html`)에 Google Tag Manager(`GTM-NGWMQ3RD`)가 들어 있다. 클릭만으로는 무엇을 담았는지·결제가 끝났는지 알 수 없어서, 앱이 **성공한 순간에만** `window.dataLayer.push()`로 알린다. 실패·취소·한도 초과로 아무것도 바뀌지 않았으면 보내지 않는다.

코드 위치: `public/v6/app.js`의 `track()`(정의), `add()`(담기), `pay()`(결제 승인).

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

- 모의 결제 API가 `approved`를 돌려준 뒤에만 보낸다. 실패·결과 불명은 보내지 않는다.

## GTM 설정 (GA4로 보내기)

1. **변수**: 변수 → 사용자 정의 변수 → 새로 만들기 → *데이터 영역 변수*. 위 표의 키마다 하나씩(예: 이름 `DLV - menu_name`, 데이터 영역 변수 이름 `menu_name`).
2. **트리거**: 트리거 → 새로 만들기 → *맞춤 이벤트*. 이벤트 이름 `add_to_cart` (같은 방법으로 `order_complete`).
3. **태그**: 태그 → 새로 만들기 → *Google 애널리틱스: GA4 이벤트*. 측정 ID(`G-…`), 이벤트 이름 `add_to_cart`, 이벤트 매개변수에 `menu_name` = `{{DLV - menu_name}}` 등을 넣고 2의 트리거를 연결.
4. **확인**: 미리보기(Preview)로 사이트를 열고 메뉴를 담아 Tag Assistant 왼쪽 목록에 `add_to_cart`가 뜨는지, 태그가 *Fired*인지 본다.
5. **게시**: 제출 → 게시. 게시 전에는 미리보기에서만 동작한다.

## 한 번에 가져오기 (GTM 컨테이너 파일)

위 1~3을 손으로 만드는 대신 [`gtm/uxpresso-gtm-container.json`](gtm/uxpresso-gtm-container.json)을 가져올 수 있다. 태그 3개(Google 태그, GA4 이벤트 `add_to_cart`·`order_complete`), 트리거 2개, 변수 11개(GA4 측정 ID 상수 `G-2K14QRRLKN` + 데이터 영역 변수 10개)가 들어 있다. GA4 이벤트에는 `currency: KRW`를 함께 보낸다.

1. GTM → 관리 → **컨테이너 가져오기** → 파일 선택 → 작업공간 **기존**(현재 작업공간) → **덮어쓰기** → 확인. 덮어쓰기는 작업공간의 기존 태그·트리거·변수를 지운다(이전에 게시한 버전은 버전 기록에 남는다).
2. 미리보기로 확인 → 제출 → 게시.
3. GA4 보고서에서 `menu_name`·`via` 등을 보려면 GA4 → 관리 → **맞춤 정의**에서 이벤트 범위 맞춤 측정기준으로 등록한다(등록 전 데이터는 소급되지 않는다).
