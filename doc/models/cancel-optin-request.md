
# Cancel Optin Request

'cancel-optin' Request - General Parameters

*This model accepts additional fields of type Object.*

## Structure

`CancelOptinRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>Multiple requests received with the same merchant-request-id will be handled idempotently within the idempotency window.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `MerchantOptinId` | `String` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantOptinId() | setMerchantOptinId(String merchantOptinId) |
| `OptinId` | `String` | Optional | Boku-assigned unique opt-in ID for the consumer.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getOptinId() | setOptinId(String optinId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.CancelOptinRequest;
import java.io.IOException;

CancelOptinRequest cancelOptinRequest = new CancelOptinRequest.Builder(
    "gatewaymerchant",
    "1002006"
)
.merchantOptinId("merchant-optin-id6")
.optinId("IVXecDoa2f6Y3oOqp1f7")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

