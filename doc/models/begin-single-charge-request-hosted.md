
# Begin Single Charge Request Hosted

*This model accepts additional fields of type Object.*

## Structure

`BeginSingleChargeRequestHosted`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ForwardUrl` | `String` | Required | Supplies the URL for Boku to redirect the consumer back to the merchant UI to complete authentication.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `2048` | String getForwardUrl() | setForwardUrl(String forwardUrl) |
| `QrInfo` | [`BeginSingleChargeRequestQrInfo`](../../doc/models/begin-single-charge-request-qr-info.md) | Optional | 'Begin Single Charge request QR info' - General Parameters | BeginSingleChargeRequestQrInfo getQrInfo() | setQrInfo(BeginSingleChargeRequestQrInfo qrInfo) |
| `UseMobileFlow` | `Boolean` | Optional | True if a mobile-optimized purchase flow should be used for this request, false otherwise.<br><br>Example: A non-mobile-optimized flow could display a QR code on the user's mobile. The user would be unable to scan the QR code because they are already on their mobile.<br><br>A mobile-optimized flow could display a mobile login page to the user.<br><br>**Default**: `false` | Boolean getUseMobileFlow() | setUseMobileFlow(Boolean useMobileFlow) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.BeginSingleChargeRequestHosted;
import com.boku.gbapi4stage.models.BeginSingleChargeRequestQrInfo;
import com.boku.gbapi4stage.models.Type;
import java.io.IOException;

BeginSingleChargeRequestHosted beginSingleChargeRequestHosted = new BeginSingleChargeRequestHosted.Builder(
    "https://www.boku.com/forward"
)
.qrInfo(new BeginSingleChargeRequestQrInfo.Builder(
        Type.QRCONTENT
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.useMobileFlow(false)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

