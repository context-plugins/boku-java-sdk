
# Query Refund Request

'query-refund' Request

*This model accepts additional fields of type Object.*

## Structure

`QueryRefundRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Country` | `String` | Required | ISO 3166-1 alpha-2 country code within which to search for refunds.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRefundId` | `String` | Optional | The merchant-refund-id of the original refund-charge-request.<br><br>Can match multiple transactions<br><br>Required if refund-id is not provided.  Do not include if refund-id is provided.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `128` | String getMerchantRefundId() | setMerchantRefundId(String merchantRefundId) |
| `RefundId` | `String` | Optional | The refund-id returned from the original refund-charge-response.<br><br>Will match only a single transaction.<br><br>Required if merchant-refund-id is not provided.  Do not include if merchant-refund-id is provided.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `24` | String getRefundId() | setRefundId(String refundId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.QueryRefundRequest;
import java.io.IOException;

QueryRefundRequest queryRefundRequest = new QueryRefundRequest.Builder(
    "GB",
    "gatewaymerchant"
)
.merchantRefundId("merchant-refund-id0")
.refundId("875661634570289152")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

