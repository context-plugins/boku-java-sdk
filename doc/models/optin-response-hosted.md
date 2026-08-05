
# Optin Response Hosted

Provides information for proceeding with a hosted opt-in.

*This model accepts additional fields of type Object.*

## Structure

`OptinResponseHosted`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OptinUrl` | `String` | Required | Boku-provided URL for the opt-in UI presented to the consumer.<br><br>**Constraints**: *Maximum Length*: `2048` | String getOptinUrl() | setOptinUrl(String optinUrl) |
| `QrInfo` | [`OptinResponseQrInfo`](../../doc/models/optin-response-qr-info.md) | Optional | - | OptinResponseQrInfo getQrInfo() | setQrInfo(OptinResponseQrInfo qrInfo) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.OptinResponseHosted;
import com.boku.gbapi4stage.models.OptinResponseQrInfo;
import com.boku.gbapi4stage.models.Type;
import java.io.IOException;

OptinResponseHosted optinResponseHosted = new OptinResponseHosted.Builder(
    "https://www.issuer.com/optin/2032405"
)
.qrInfo(new OptinResponseQrInfo.Builder(
        "source2",
        Type.QRCONTENT
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

