
# Timeout

Specifies how long to block waiting for a response

*This model accepts additional fields of type Object.*

## Structure

`Timeout`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `After` | `long` | Required | Maximum time to block before returning a response, in milliseconds. The value `0` means do not block, and there is no way to specify infinity.<br><br>**Default**: `0L`<br><br>**Constraints**: `>= 0`, `<= 60000` | long getAfter() | setAfter(long after) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.Timeout;
import java.io.IOException;

Timeout timeout = new Timeout.Builder(
    10000L
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

