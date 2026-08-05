
# Begin Single Charge Response Hosted

*This model accepts additional fields of type Object.*

## Structure

`BeginSingleChargeResponseHosted`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RedirectUrl` | `String` | Required | URL, where the user should be redirected to so the charge, can be authorized<br><br>**Constraints**: *Maximum Length*: `2048` | String getRedirectUrl() | setRedirectUrl(String redirectUrl) |
| `QrInfo` | [`BeginSingleChargeResponseQrInfo`](../../doc/models/begin-single-charge-response-qr-info.md) | Optional | - | BeginSingleChargeResponseQrInfo getQrInfo() | setQrInfo(BeginSingleChargeResponseQrInfo qrInfo) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.BeginSingleChargeResponseHosted;
import com.boku.gbapi4stage.models.BeginSingleChargeResponseQrInfo;
import com.boku.gbapi4stage.models.Type;
import java.io.IOException;

BeginSingleChargeResponseHosted beginSingleChargeResponseHosted = new BeginSingleChargeResponseHosted.Builder(
    "https://www.superwallet.com/authorize"
)
.qrInfo(new BeginSingleChargeResponseQrInfo.Builder(
        "source2",
        Type.QRCONTENT
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

