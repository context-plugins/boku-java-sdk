
# Query Charge Request

'query-charge' Request

*This model accepts additional fields of type Object.*

## Structure

`QueryChargeRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Country` | `String` | Required | Country code within which to search for charges<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `ChargeId` | `String` | Optional | The charge-id returned from the original charge response.<br><br>Will match only a single transaction.<br><br>Required if merchant-request-id or merchant-transaction-id are not provided. Do not include if merchant-request-id or merchant-transaction-id are provided.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `24` | String getChargeId() | setChargeId(String chargeId) |
| `MerchantRequestId` | `String` | Optional | The merchant-request-id of the original charge request.<br>Will match only a single transaction.<br><br>**Note:** merchant-request-id is only valid within 24 hours of the original charge request. After this time, it will return no results.<br><br>Required if charge-id or merchant-transaction-id are not provided. Do not include if charge-id or merchant-transaction-id are provided.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `MerchantTransactionId` | `String` | Optional | Merchant-assigned transaction ID supplied in the original charge request.<br><br>May match multiple transactions in the case where the merchant reuses merchant-transaction-ids across different request IDs, as Boku does not enforce uniqueness on this value.<br><br>Required if charge-id or merchant-request-id are not provided.  Do not include if merchant-request-id or charge-id are provided.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantTransactionId() | setMerchantTransactionId(String merchantTransactionId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.QueryChargeRequest;
import java.io.IOException;

QueryChargeRequest queryChargeRequest = new QueryChargeRequest.Builder(
    "GB",
    "gatewaymerchant"
)
.chargeId("charge-id8")
.merchantRequestId("merchant-request-id2")
.merchantTransactionId("9002005")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

