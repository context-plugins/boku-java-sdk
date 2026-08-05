
# Optin Response Qr Info

*This model accepts additional fields of type Object.*

## Structure

`OptinResponseQrInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Source` | `String` | Required | - | String getSource() | setSource(String source) |
| `Type` | [`Type`](../../doc/models/type.md) | Required | - | Type getType() | setType(Type type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.OptinResponseQrInfo;
import com.boku.gbapi4stage.models.Type;
import java.io.IOException;

OptinResponseQrInfo optinResponseQrInfo = new OptinResponseQrInfo.Builder(
    "source4",
    Type.QRIMAGELINK
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

