
# Charge plus Optin Response Hosted

*This model accepts additional fields of type Object.*

## Structure

`ChargePlusOptinResponseHosted`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RedirectUrl` | `String` | Required | URL, where the user should be redirected to so the charge can be authorized<br><br>**Constraints**: *Maximum Length*: `2048` | String getRedirectUrl() | setRedirectUrl(String redirectUrl) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.ChargePlusOptinResponseHosted;
import java.io.IOException;

ChargePlusOptinResponseHosted chargePlusOptinResponseHosted = new ChargePlusOptinResponseHosted.Builder(
    "https://www.superwallet.com/authorize"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

