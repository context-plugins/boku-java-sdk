
# Validate Optin Request

'validate-optin' Request - General Parameters

*This model accepts additional fields of type Object.*

## Structure

`ValidateOptinRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>Multiple requests received with the same merchant-request-id will be handled idempotently within the idempotency window.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `OptinType` | [`OptinType`](../../doc/models/optin-type.md) | Required | Specifies which method to use to perform the opt-in. | OptinType getOptinType() | setOptinType(OptinType optinType) |
| `MerchantOptinId` | `String` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantOptinId() | setMerchantOptinId(String merchantOptinId) |
| `OptinId` | `String` | Optional | Boku-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getOptinId() | setOptinId(String optinId) |
| `OptinRequestId` | `String` | Optional | The merchant-assigned ID used as `merchant-request-id` in the original opt-in request.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getOptinRequestId() | setOptinRequestId(String optinRequestId) |
| `Otp` | `String` | Optional | **Required if optin-type == OTP**.<br><br>One-time PIN entered by consumer. This parameter has a minimum size of 4 characters.<br><br>**Constraints**: *Minimum Length*: `4`, *Maximum Length*: `10` | String getOtp() | setOtp(String otp) |
| `Timeout` | [`Timeout`](../../doc/models/timeout.md) | Optional | Specifies how long to block waiting for a response | Timeout getTimeout() | setTimeout(Timeout timeout) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.OptinType;
import com.boku.gbapi4stage.models.ValidateOptinRequest;
import java.io.IOException;

ValidateOptinRequest validateOptinRequest = new ValidateOptinRequest.Builder(
    "gatewaymerchant",
    "2032405",
    OptinType.HOSTED
)
.merchantOptinId("merchant-optin-id2")
.optinId("IVXecDoa2f6Y3oOqp1f7")
.optinRequestId("optin-request-id2")
.otp("otp4")
.timeout(null)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

