
# Begin Single Charge Request Qr Info

'Begin Single Charge request QR info' - General Parameters

*This model accepts additional fields of type Object.*

## Structure

`BeginSingleChargeRequestQrInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`Type`](../../doc/models/type.md) | Required | - | Type getType() | setType(Type type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.BeginSingleChargeRequestQrInfo;
import com.boku.gbapi4stage.models.Type;
import java.io.IOException;

BeginSingleChargeRequestQrInfo beginSingleChargeRequestQrInfo = new BeginSingleChargeRequestQrInfo.Builder(
    Type.QRCONTENT
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

