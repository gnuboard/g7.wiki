# 결제 연동 API/인터페이스 명세

> **목적**: 새로운 PG 플러그인(예: 카카오페이, 네이버페이)을 개발할 때 구현해야 할 훅, 모델 필드, Enum, 설정 스키마를 정의합니다.

---

## TL;DR (5초 요약)

```text
1. HookListenerInterface 구현 → getSubscribedHooks()로 3개 Filter 훅 구독
2. 필수 훅: registered_pg_providers (PG 등록), get_client_config (SDK 설정), refund (환불)
3. plugin.php → getSettingsSchema()로 PG 키/모드/리다이렉트 URL 설정 스키마 정의
4. OrderPayment: pg_provider, transaction_id, payment_meta 필드에 PG 응답 저장
5. PaymentStatusEnum 8개 상태 / PaymentMethodEnum 8개 수단 — needsPgProvider()로 PG 필요 여부 판별
```

---

## 1. PG 플러그인 아키텍처 개요

```
┌─────────────────────────────────────────────────────┐
│              sirsoft-ecommerce (모듈)                 │
│                                                      │
│  OrderProcessingService                              │
│    ├── completePayment()  ← PG 콜백에서 호출         │
│    ├── failPayment()      ← PG 실패 시 호출          │
│    └── validatePaymentAmount()  ← 금액 검증          │
│                                                      │
│  OrderCancellationService                            │
│    └── executePgRefund()                             │
│         └─→ Hook: payment.refund ──→ PG 환불 API     │
│                                                      │
│  PaymentConfigController                             │
│    └── clientConfig()                                │
│         └─→ Hook: get_client_config ──→ SDK 설정     │
│                                                      │
│  ──── Filter 훅 ──────────────────────────────────── │
│  • registered_pg_providers  ← PG 목록에 등록         │
│  • get_client_config        ← 프론트엔드 SDK 설정    │
│  • refund                   ← PG 환불 API 호출       │
└───────────────────────┬─────────────────────────────┘
                        │ Hook 구독
┌───────────────────────▼─────────────────────────────┐
│             your-pg-plugin (플러그인)                 │
│                                                      │
│  RegisterPgProviderListener                          │
│    ├── registerProvider()    ← PG 목록 등록           │
│    └── getClientConfig()    ← SDK 설정 제공           │
│                                                      │
│  PaymentRefundListener                               │
│    └── processRefund()      ← PG 환불 API 호출       │
│                                                      │
│  PaymentCallbackController                           │
│    ├── success()  → completePayment() 호출            │
│    └── fail()     → failPayment() 호출               │
│                                                      │
│  PgApiService (PG사별 REST API 래퍼)                  │
└─────────────────────────────────────────────────────┘
```

---

## 2. HookListenerInterface

PG 플러그인의 리스너는 반드시 이 인터페이스를 구현해야 합니다.

**파일**: `app/Contracts/Extension/HookListenerInterface.php`

```php
interface HookListenerInterface
{
    /**
     * 구독할 훅 매핑 반환
     *
     * @return array [
     *     '훅이름' => [
     *         'method' => '메서드명',
     *         'type' => 'filter',    // 'filter' 명시 필수 (반환값 사용)
     *         'priority' => 10,      // 숫자가 낮을수록 먼저 실행
     *     ],
     * ]
     */
    public static function getSubscribedHooks(): array;

    /**
     * 기본 핸들러 (개별 메서드 사용 시 비워둠)
     */
    public function handle(...$args): void;
}
```

---

## 3. 필수 Filter 훅 3개

### 3-1. `sirsoft-ecommerce.payment.registered_pg_providers`

PG 제공자 목록에 자신을 등록합니다. 관리자 설정 UI에 PG 선택지로 노출됩니다.

<img width="1612" height="856" alt="image" src="https://github.com/user-attachments/assets/c1cf79ba-7c0c-4b31-b5f6-bcd7f9e88b77" />


| 항목 | 값 |
|------|-----|
| 타입 | Filter |
| 파라미터 | `array $providers` — 기존 등록된 PG 목록 |
| 반환 | `array $providers` — PG를 추가한 목록 |
| 호출 시점 | 이커머스 설정 페이지 로드 시 |

**Provider 구조체**:

```php
[
    'id' => 'your_pg_id',           // PG 식별자 (OrderPayment.pg_provider에 저장됨)
    'name' => [
        'ko' => 'PG사 이름',
        'en' => 'PG Provider Name',
    ],
    'icon' => 'credit-card',        // FontAwesome 아이콘명
    'supported_methods' => ['card'], // 지원 결제수단 (PaymentMethodEnum 값)
]
```

**구현 예시**:

```php
public function registerProvider(array $providers): array
{
    $providers[] = [
        'id' => 'my_pg',
        'name' => ['ko' => '마이PG', 'en' => 'MyPG'],
        'icon' => 'credit-card',
        'supported_methods' => ['card', 'vbank', 'bank'],
    ];

    return $providers;
}
```

**훅 호출 후 최종 결과 예시** (여러 PG 플러그인이 등록된 경우):

```php
// HookManager::applyFilters 결과
[
    ['id' => 'pg_a', 'name' => ['ko' => 'A페이', ...], 'icon' => '...', 'supported_methods' => ['card']],
    ['id' => 'pg_b', 'name' => ['ko' => 'B페이', ...], 'icon' => '...', 'supported_methods' => ['card', 'vbank']],
]
```

### 3-2. `sirsoft-ecommerce.payment.get_client_config`

프론트엔드 결제 SDK에 전달할 설정을 반환합니다.

| 항목 | 값 |
|------|-----|
| 타입 | Filter |
| 파라미터 | `(array $config, string $provider)` |
| 반환 | `array $config` — SDK 설정 |
| 호출 시점 | 체크아웃 페이지에서 `GET /api/modules/sirsoft-ecommerce/shop/payment-config/{provider}` 호출 시 |

**API 요청/응답 예시**:

```
GET /api/modules/sirsoft-ecommerce/shop/payment-config/my_pg
Authorization: Bearer {token}
```

```json
{
    "success": true,
    "data": {
        "client_key": "ck_live_xxxxxxxxxxxxxxxx",
        "sdk_url": "https://js.my-pg.com/v2/sdk.js",
        "callback_urls": {
            "success": "/plugins/vendor-mypg/payment/success",
            "fail": "/plugins/vendor-mypg/payment/fail"
        }
    }
}
```

**반환 구조체**:

```php
[
    'client_key' => 'ck_live_xxxxxxxx',                        // 프론트엔드용 공개 키
    'sdk_url' => 'https://js.my-pg.com/v2/sdk.js',            // SDK 스크립트 URL
    'callback_urls' => [
        'success' => '/plugins/{vendor-plugin}/payment/success',
        'fail' => '/plugins/{vendor-plugin}/payment/fail',
    ],
    // PG별 추가 설정 (선택)
]
```

**구현 예시**:

```php
public function getClientConfig(array $config, string $provider): array
{
    if ($provider !== 'my_pg') {
        return $config;  // 다른 PG면 스킵 (필수!)
    }

    $settings = plugin_settings('vendor-mypg');
    $isTest = $settings['is_test_mode'] ?? true;

    return array_merge($config, [
        'client_key' => $isTest
            ? ($settings['test_client_key'] ?? '')
            : ($settings['live_client_key'] ?? ''),
        'sdk_url' => 'https://js.my-pg.com/v2/sdk.js',
        'callback_urls' => [
            'success' => '/plugins/vendor-mypg/payment/success',
            'fail' => '/plugins/vendor-mypg/payment/fail',
        ],
    ]);
}
```

### 3-3. `sirsoft-ecommerce.payment.refund`

주문 취소/환불 시 PG 결제 취소 API를 호출합니다.

| 항목 | 값 |
|------|-----|
| 타입 | Filter |
| 파라미터 | `(array $result, Order $order, OrderPayment $payment, float $refundAmount, ?string $reason)` |
| 반환 | `array` — 환불 결과 구조체 |
| 호출 시점 | `OrderCancellationService::executePgRefund()` 내부 |

**반환 구조체**:

```php
// 성공 시
[
    'success' => true,
    'error_code' => null,
    'error_message' => null,
    'transaction_id' => 'cancel_tx_20260410_001',  // PG 취소 트랜잭션 ID
]

// 실패 시
[
    'success' => false,
    'error_code' => 'PG_API_ERROR',
    'error_message' => '잔액 부족으로 환불 불가',
    'transaction_id' => null,
]
```

**구현 예시**:

```php
public function processRefund(
    array $result,
    Order $order,
    OrderPayment $payment,
    float $refundAmount,
    ?string $reason = null,
): array {
    // 1. 자기 PG가 아닌 경우 스킵 (필수!)
    if ($payment->pg_provider !== 'my_pg') {
        return $result;
    }

    // 2. 트랜잭션 ID 확인
    $paymentKey = $payment->transaction_id;
    if (! $paymentKey) {
        return [
            'success' => false,
            'error_code' => 'MISSING_PAYMENT_KEY',
            'error_message' => '결제 키가 없습니다.',
            'transaction_id' => null,
        ];
    }

    try {
        // 3. PG 환불 API 호출
        $response = $this->apiService->cancelPayment($paymentKey, $reason, (int) $refundAmount);

        return [
            'success' => true,
            'error_code' => null,
            'error_message' => null,
            'transaction_id' => $response['cancel_transaction_id'] ?? $paymentKey,
        ];
    } catch (\Exception $e) {
        return [
            'success' => false,
            'error_code' => 'PG_API_ERROR',
            'error_message' => $e->getMessage(),
            'transaction_id' => null,
        ];
    }
}
```

---

## 4. 결제 콜백 API

PG 결제 완료/실패 후 브라우저가 리다이렉트하는 콜백 엔드포인트입니다.

### 4-1. 성공 콜백

```
GET /plugins/{vendor-plugin}/payment/success
    ?paymentKey={PG_PAYMENT_KEY}
    &orderId={ORDER_NUMBER}
    &amount={PAID_AMOUNT}
```

| 파라미터 | 타입 | 설명 |
|----------|------|------|
| `paymentKey` | string | PG사 결제 고유 키 |
| `orderId` | string | 주문번호 (G7 주문번호) |
| `amount` | integer | 결제 금액 (원 단위) |

**처리 결과**: 주문 완료 페이지로 302 리다이렉트

```
302 Found
Location: /shop/orders/ORD-20260410-0001/complete
```

**에러 시**: 체크아웃 페이지로 리다이렉트 (쿼리 파라미터에 에러 정보 포함)

```
302 Found
Location: /shop/checkout?error=amount_mismatch&orderId=ORD-20260410-0001
```

### 4-2. 실패 콜백

```
GET /plugins/{vendor-plugin}/payment/fail
    ?code={ERROR_CODE}
    &message={ERROR_MESSAGE}
    &orderId={ORDER_NUMBER}
```

| 파라미터 | 타입 | 설명 |
|----------|------|------|
| `code` | string\|null | PG사 에러 코드 |
| `message` | string\|null | 에러 메시지 |
| `orderId` | string\|null | 주문번호 |

**처리 결과**: 체크아웃 페이지로 302 리다이렉트

```
302 Found
Location: /shop/checkout?error=USER_CANCEL&message=사용자+취소&orderId=ORD-20260410-0001
```

---

## 5. completePayment 호출 시 paymentData 매핑

성공 콜백에서 `OrderProcessingService::completePayment()`를 호출할 때, PG 응답을 `paymentData` 배열로 매핑합니다.

**호출 예시**:

```php
$this->orderService->completePayment($order, [
    'transaction_id' => 'pg_pay_abc123',           // PG 트랜잭션 ID (필수)
    'card_approval_number' => '12345678',           // 카드 승인번호
    'card_number_masked' => '****-****-****-1234',  // 마스킹 카드번호
    'card_name' => '삼성카드',                       // 카드사명
    'card_installment_months' => 3,                 // 할부 개월수 (0=일시불)
    'is_interest_free' => true,                     // 무이자 여부
    'embedded_pg_provider' => null,                 // 간편결제 제공자 (해당 시)
    'receipt_url' => 'https://pg.example.com/receipt/abc123',
    'payment_meta' => [
        'method' => 'CARD',
        'pg_raw_response' => $pgResponse,           // PG 원본 응답 보존
    ],
    'payment_device' => 'pc',                       // 'pc' 또는 'mobile'
], $pgAmount);  // ← PG 금액 (2단계 검증용, 필수)
```

**paymentData 키 전체 목록**:

| 키 | 타입 | 필수 | 설명 |
|----|------|------|------|
| `transaction_id` | string | **필수** | PG 트랜잭션 ID (환불 시 사용) |
| `card_approval_number` | string\|null | 선택 | 카드 승인번호 |
| `card_number_masked` | string\|null | 선택 | 마스킹된 카드번호 |
| `card_name` | string\|null | 선택 | 카드사명 |
| `card_installment_months` | int\|null | 선택 | 할부 개월수 (0=일시불) |
| `is_interest_free` | bool\|null | 선택 | 무이자 할부 여부 |
| `embedded_pg_provider` | string\|null | 선택 | 간편결제 제공자명 |
| `receipt_url` | string\|null | 선택 | 영수증 URL |
| `payment_meta` | array\|null | 권장 | PG 원본 응답 등 메타데이터 |
| `payment_device` | string\|null | 선택 | `'pc'` 또는 `'mobile'` |

---

## 6. OrderPayment 모델 필드 명세

**테이블**: `ecommerce_order_payments`
**모델**: `Modules\Sirsoft\Ecommerce\Models\OrderPayment`

### 기본 정보

| 필드 | 타입 | 설명 | PG 플러그인 사용 |
|------|------|------|-----------------|
| `order_id` | bigint | 주문 FK | 자동 |
| `payment_status` | PaymentStatusEnum | 결제 상태 | 자동 (completePayment 내부) |
| `pg_provider` | string | PG 식별자 (`'my_pg'` 등) | 자동 (주문 생성 시) |
| `embedded_pg_provider` | string\|null | 간편결제 제공자 | paymentData로 전달 |
| `transaction_id` | string\|null | PG 트랜잭션 ID | paymentData로 전달 |
| `merchant_order_id` | string\|null | 가맹점 주문번호 | 자동 (주문번호) |
| `payment_method` | PaymentMethodEnum | 결제수단 | 자동 (주문 생성 시) |
| `payment_device` | string\|null | 결제 디바이스 (`'pc'`/`'mobile'`) | paymentData로 전달 |

### 금액 정보

| 필드 | 타입 | 설명 |
|------|------|------|
| `paid_amount_local` | decimal(12,2) | 결제 금액 (로컬 통화) |
| `paid_amount_base` | decimal(12,2) | 결제 금액 (기준 통화) |
| `vat_amount` | decimal(12,2) | 부가세 |
| `currency` | string | 통화 코드 (KRW) |
| `currency_snapshot` | json | 환율 스냅샷 |
| `mc_paid_amount` | json | 다중 통화 결제 금액 |

### 카드 결제 정보 (PG 응답에서 매핑)

| 필드 | 타입 | 설명 | paymentData 키 |
|------|------|------|----------------|
| `card_name` | string\|null | 카드사명 | `card_name` |
| `card_number_masked` | string\|null | 마스킹된 카드번호 | `card_number_masked` |
| `card_approval_number` | string\|null | 승인번호 | `card_approval_number` |
| `card_installment_months` | int | 할부 개월수 (0=일시불) | `card_installment_months` |
| `is_interest_free` | bool | 무이자 할부 여부 | `is_interest_free` |

### 가상계좌 정보

| 필드 | 타입 | 설명 |
|------|------|------|
| `vbank_code` | string\|null | 은행 코드 |
| `vbank_name` | string\|null | 은행명 |
| `vbank_number` | string\|null | 계좌번호 |
| `vbank_holder` | string\|null | 예금주 |
| `vbank_due_at` | datetime\|null | 입금 기한 |
| `vbank_issued_at` | datetime\|null | 발급 시각 |

### 무통장입금 정보

| 필드 | 타입 | 설명 |
|------|------|------|
| `dbank_code` | string\|null | 은행 코드 |
| `dbank_name` | string\|null | 은행명 |
| `dbank_account` | string\|null | 계좌번호 |
| `dbank_holder` | string\|null | 예금주 |
| `depositor_name` | string\|null | 입금자명 |
| `deposit_due_at` | datetime\|null | 입금 기한 |

### 현금영수증

| 필드 | 타입 | 설명 |
|------|------|------|
| `is_cash_receipt_requested` | bool | 현금영수증 요청 여부 |
| `is_cash_receipt_issued` | bool | 발급 여부 |
| `cash_receipt_type` | string\|null | 유형 (소득공제/지출증빙) |
| `cash_receipt_identifier` | string\|null | 발급 번호 |
| `cash_receipt_issued_at` | datetime\|null | 발급 시각 |

### 취소/환불 정보

| 필드 | 타입 | 설명 |
|------|------|------|
| `cancelled_amount` | decimal(12,2) | 누적 취소 금액 |
| `cancelled_vat_amount` | decimal(12,2) | 누적 취소 부가세 |
| `cancel_reason` | string\|null | 마지막 취소 사유 |
| `cancel_history` | json | 취소 이력 배열 |
| `mc_cancelled_amount` | json | 다중 통화 취소 금액 |

### 메타/기타

| 필드 | 타입 | 설명 | paymentData 키 |
|------|------|------|----------------|
| `receipt_url` | string\|null | 영수증 URL | `receipt_url` |
| `payment_meta` | json | PG 원본 응답 등 메타데이터 | `payment_meta` |
| `user_agent` | string\|null | User-Agent | 자동 |
| `payment_name` | string\|null | 결제 상품명 | 자동 |
| `payment_started_at` | datetime\|null | 결제 시작 시각 | 자동 |
| `paid_at` | datetime\|null | 결제 완료 시각 | 자동 (completePayment 내부) |
| `cancelled_at` | datetime\|null | 취소 시각 | 자동 |

---

## 7. PaymentStatusEnum

**파일**: `modules/_bundled/sirsoft-ecommerce/src/Enums/PaymentStatusEnum.php`

| 값 | 의미 | Variant | 설명 |
|----|------|---------|------|
| `ready` | 결제대기 | secondary | 주문 생성 직후 |
| `in_progress` | 결제진행중 | info | PG 결제창 진입 |
| `waiting_deposit` | 입금대기 | warning | 가상계좌 발급 후 |
| `paid` | 결제완료 | success | 결제 성공 확인 |
| `partial_cancelled` | 부분취소 | warning | 일부 금액만 취소 |
| `cancelled` | 전체취소 | danger | 전액 취소 |
| `failed` | 결제실패 | danger | PG 결제 실패 |
| `expired` | 기한만료 | secondary | 가상계좌 입금 기한 초과 |

---

## 8. PaymentMethodEnum

**파일**: `modules/_bundled/sirsoft-ecommerce/src/Enums/PaymentMethodEnum.php`

| 값 | 의미 | `isPgPayment()` | `needsPgProvider()` |
|----|------|-----------------|---------------------|
| `card` | 신용카드 | true | **true** |
| `vbank` | 가상계좌 | true | **true** |
| `dbank` | 무통장입금 (수동) | true | false |
| `bank` | 계좌이체 | true | **true** |
| `phone` | 휴대폰결제 | true | **true** |
| `point` | 포인트결제 | false | false |
| `deposit` | 예치금결제 | false | false |
| `free` | 무료 (전액 할인) | false | false |

> `needsPgProvider() === true`인 결제수단만 PG 플러그인이 처리해야 합니다.

---

## 9. plugin.php 설정 스키마 작성법

**파일**: `plugins/_bundled/{vendor-plugin}/plugin.php`

PG 플러그인은 `AbstractPlugin`을 상속하고 4개 메서드를 구현합니다:

### getDependencies()

```php
public function getDependencies(): array
{
    return [
        'sirsoft-ecommerce' => '>=1.0.0',  // 이커머스 모듈 의존 필수
    ];
}
```

### getSettingsSchema()

<img width="1620" height="1023" alt="image" src="https://github.com/user-attachments/assets/fe096dac-4dcb-4628-820a-9923e28d5396" />


관리자 설정 UI를 자동 생성합니다. 권장 스키마:

```php
public function getSettingsSchema(): array
{
    return [
        'is_test_mode' => [
            'type' => 'boolean',
            'default' => true,
            'label' => ['ko' => '테스트 모드', 'en' => 'Test Mode'],
            'hint' => ['ko' => '실제 결제 미발생', 'en' => 'No real payments'],
        ],
        'test_client_key' => [
            'type' => 'string',
            'default' => '',
            'label' => ['ko' => '테스트 클라이언트 키', 'en' => 'Test Client Key'],
        ],
        'test_secret_key' => [
            'type' => 'string',
            'default' => '',
            'sensitive' => true,  // 비밀키는 반드시 sensitive: true
            'label' => ['ko' => '테스트 시크릿 키', 'en' => 'Test Secret Key'],
        ],
        'live_client_key' => [
            'type' => 'string',
            'default' => '',
            'label' => ['ko' => '라이브 클라이언트 키', 'en' => 'Live Client Key'],
        ],
        'live_secret_key' => [
            'type' => 'string',
            'default' => '',
            'sensitive' => true,
            'label' => ['ko' => '라이브 시크릿 키', 'en' => 'Live Secret Key'],
        ],
        'redirect_success_url' => [
            'type' => 'string',
            'default' => '/shop/orders/{orderId}/complete',
            'label' => ['ko' => '결제 성공 URL', 'en' => 'Success Redirect URL'],
            'hint' => ['ko' => '{orderId}는 주문번호로 치환됩니다.', 'en' => '{orderId} is replaced.'],
        ],
        'redirect_fail_url' => [
            'type' => 'string',
            'default' => '/shop/checkout',
            'label' => ['ko' => '결제 실패 URL', 'en' => 'Fail Redirect URL'],
        ],
    ];
}
```

### getHookListeners()

```php
public function getHookListeners(): array
{
    return [
        Listeners\RegisterPgProviderListener::class,
        Listeners\PaymentRefundListener::class,
    ];
}
```

### getHooks() (선택)

플러그인 자체 훅을 정의합니다. 다른 플러그인이 이 훅을 구독할 수 있습니다.

```php
public function getHooks(): array
{
    return [
        [
            'name' => 'vendor-mypg.payment.before_confirm',
            'type' => 'action',
            'description' => ['ko' => '결제 승인 전', 'en' => 'Before confirm'],
        ],
    ];
}
```

---

## 10. 플러그인 디렉토리 구조 템플릿

```
plugins/_bundled/{vendor}-{plugin}/
├── plugin.php                      # AbstractPlugin 상속 (필수)
├── plugin.json                     # 메타데이터 (필수)
├── composer.json                   # Composer 의존성
├── package.json                    # npm 의존성 (프론트엔드 핸들러 사용 시)
├── CHANGELOG.md                    # 버전별 변경사항
├── config/
│   └── settings/
│       └── defaults.json           # 기본 설정값
├── src/
│   ├── Controllers/
│   │   └── PaymentCallbackController.php  # PG 콜백 처리
│   ├── Http/
│   │   └── Requests/
│   │       ├── SuccessCallbackRequest.php # 성공 콜백 검증
│   │       └── FailCallbackRequest.php    # 실패 콜백 검증
│   ├── Listeners/
│   │   ├── RegisterPgProviderListener.php # PG 등록 + SDK 설정
│   │   └── PaymentRefundListener.php      # 환불 처리
│   ├── Services/
│   │   └── PgApiService.php               # PG REST API 래퍼
│   └── routes/
│       └── web.php                        # 콜백 라우트
├── resources/
│   ├── lang/
│   │   ├── ko/
│   │   │   └── messages.php               # 한국어 메시지
│   │   └── en/
│   │       └── messages.php               # 영어 메시지
│   └── layouts/
│       └── admin/                         # 관리자 설정 레이아웃 (선택)
└── tests/                                 # 테스트
```

### 필수 파일 체크리스트

- [ ] `plugin.php` — AbstractPlugin 상속, getDependencies/getSettingsSchema/getHookListeners 구현
- [ ] `plugin.json` — 메타데이터 (identifier, version, name, description 등)
- [ ] `src/Listeners/RegisterPgProviderListener.php` — PG 등록 + SDK 설정 훅
- [ ] `src/Listeners/PaymentRefundListener.php` — 환불 훅
- [ ] `src/Controllers/PaymentCallbackController.php` — 결제 콜백 처리
- [ ] `src/Services/PgApiService.php` — PG API 래퍼
- [ ] `src/routes/web.php` — 콜백 라우트

---

## 관련 문서

- [주문/결제 처리 플로우](./주문-결제-처리-플로우) — 전체 결제 플로우와 훅 발동 시점
- [콜백/웹훅 처리 가이드](./콜백-웹훅-처리-가이드) — 콜백 구현 패턴과 보안
- [훅 시스템](https://github.com/gnuboard/g7/blob/main/docs/extension/hooks.md) — G7 훅 시스템 기초
- [플러그인 개발 가이드](https://github.com/gnuboard/g7/blob/main/docs/extension/plugin-development.md) — 플러그인 구조와 라이프사이클
- 참고 구현: [`plugins/_bundled/sirsoft-tosspayments/`](https://github.com/gnuboard/g7/tree/main/plugins/_bundled/sirsoft-tosspayments) (토스페이먼츠 플러그인)
