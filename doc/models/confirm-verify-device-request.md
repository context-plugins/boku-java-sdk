
# Confirm Verify Device Request

'confirm-verify-device' Request - General Parameters

*This model accepts additional fields of type Object.*

## Structure

`ConfirmVerifyDeviceRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned request ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `Otp` | `String` | Required | One-time PIN entered by the consumer. Minimum 4 characters.<br><br>**Constraints**: *Minimum Length*: `4`, *Maximum Length*: `10` | String getOtp() | setOtp(String otp) |
| `VerifySessionId` | `long` | Required | Boku-assigned device verification session ID.<br><br>**Constraints**: `>= 1`, `<= 9.223372036854776E+18` | long getVerifySessionId() | setVerifySessionId(long verifySessionId) |
| `Country` | `String` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `MerchantOptinId` | `String` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantOptinId() | setMerchantOptinId(String merchantOptinId) |
| `OptinId` | `String` | Optional | Boku-assigned consumer opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getOptinId() | setOptinId(String optinId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.ConfirmVerifyDeviceRequest;
import java.io.IOException;

ConfirmVerifyDeviceRequest confirmVerifyDeviceRequest = new ConfirmVerifyDeviceRequest.Builder(
    "merchant-id2",
    "merchant-request-id2",
    "otp8",
    34L
)
.country("country4")
.merchantOptinId("merchant-optin-id6")
.optinId("optin-id2")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

