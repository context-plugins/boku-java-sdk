
# Precharge Notice Request

*This model accepts additional fields of type Object.*

## Structure

`PrechargeNoticeRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ChargeDate` | `LocalDateTime` | Required | - | LocalDateTime getChargeDate() | setChargeDate(LocalDateTime chargeDate) |
| `Currency` | `String` | Required | ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` | String getCurrency() | setCurrency(String currency) |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>Multiple requests received with the same merchant-request-id will be handled idempotently within the idempotency window.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `OptinId` | `String` | Required | Boku-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getOptinId() | setOptinId(String optinId) |
| `TotalAmount` | `double` | Required | **Constraints**: `>= 0.001` | double getTotalAmount() | setTotalAmount(double totalAmount) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.DateTimeHelper;
import com.boku.gbapi4stage.models.PrechargeNoticeRequest;
import java.io.IOException;

PrechargeNoticeRequest prechargeNoticeRequest = new PrechargeNoticeRequest.Builder(
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
    "currency2",
    "merchant-id0",
    "merchant-request-id6",
    "optin-id4",
    28.74D
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

