
# Optin Request Qr Info

Specifies the format and content of the QR code information returned for issuers that support QR-based processing.

*This model accepts additional fields of type Object.*

## Structure

`OptinRequestQrInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`Type`](../../doc/models/type.md) | Required | - | Type getType() | setType(Type type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.OptinRequestQrInfo;
import com.boku.gbapi4stage.models.Type;
import java.io.IOException;

OptinRequestQrInfo optinRequestQrInfo = new OptinRequestQrInfo.Builder(
    Type.QRCONTENT
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

