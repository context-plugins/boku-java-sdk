
# Check Eligibility Request

'check-eligibility' Request - General Parameters

*This model accepts additional fields of type Object.*

## Structure

`CheckEligibilityRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID. | String getMerchantId() | setMerchantId(String merchantId) |
| `Country` | `String` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `MerchantOptinId` | `String` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantOptinId() | setMerchantOptinId(String merchantOptinId) |
| `OptinId` | `String` | Optional | Boku-assigned consumer opt-in ID. | String getOptinId() | setOptinId(String optinId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.CheckEligibilityRequest;
import java.io.IOException;

CheckEligibilityRequest checkEligibilityRequest = new CheckEligibilityRequest.Builder(
    "merchant-id8"
)
.country("country8")
.merchantOptinId("merchant-optin-id0")
.optinId("optin-id6")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

