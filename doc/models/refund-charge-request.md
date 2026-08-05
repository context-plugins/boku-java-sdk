
# Refund Charge Request

'refund-charge' Request - General Parameters

*This model accepts additional fields of type Object.*

## Structure

`RefundChargeRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ChargeId` | `String` | Required | ID of the charge being refunded<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getChargeId() | setChargeId(String chargeId) |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRefundId` | `String` | Required | Merchant-assigned refund ID<br><br>_***Boku recommends merchants send this ID for future reference**_<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `128` | String getMerchantRefundId() | setMerchantRefundId(String merchantRefundId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>Multiple requests received with the same merchant-request-id will be handled idempotently within the idempotency window.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `ReasonCode` | `int` | Required | [Boku refund reason code](page:refund-reason-codes)<br><br>**Constraints**: `>= 1`, `<= 100` | int getReasonCode() | setReasonCode(int reasonCode) |
| `Country` | `String` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `Currency` | `String` | Optional | ISO 4217 three-letter currency code<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` | String getCurrency() | setCurrency(String currency) |
| `Notification` | [`RefundChargeNotification`](../../doc/models/refund-charge-notification.md) | Optional | - | RefundChargeNotification getNotification() | setNotification(RefundChargeNotification notification) |
| `RefundAmount` | `Double` | Optional | Refund amount. Defaults to the original charge request's total-amount.<br><br>**Constraints**: `>= 0.001` | Double getRefundAmount() | setRefundAmount(Double refundAmount) |
| `Settlement` | [`Settlement`](../../doc/models/settlement.md) | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Element containing settlement information about the original charge. | Settlement getSettlement() | setSettlement(Settlement settlement) |
| `SkipRetry` | `Boolean` | Optional | Flag to indicate if Boku automated retry logic should be skipped for this refund.<br><br>**Default**: `false` | Boolean getSkipRetry() | setSkipRetry(Boolean skipRetry) |
| `Timeout` | [`Timeout`](../../doc/models/timeout.md) | Optional | Specifies how long to block waiting for a response | Timeout getTimeout() | setTimeout(Timeout timeout) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.RefundChargeNotification;
import com.boku.gbapi4stage.models.RefundChargeRequest;
import com.boku.gbapi4stage.models.Settlement;
import java.io.IOException;

RefundChargeRequest refundChargeRequest = new RefundChargeRequest.Builder(
    "b368363a00bbddbf794eba33",
    "gatewaymerchant",
    "1002005",
    "1002009",
    20
)
.country("country0")
.currency("currency6")
.notification(new RefundChargeNotification.Builder(
        true
    )
    .url("https://www.boku.com/notify")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.refundAmount(53.42D)
.settlement(new Settlement.Builder()
        .accountId("account-id2")
        .currency("currency2")
        .exchangeRate(221.16D)
        .grossMerchantAmount(26.12D)
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
.skipRetry(true)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

