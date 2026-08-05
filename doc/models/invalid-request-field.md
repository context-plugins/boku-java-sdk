
# Invalid Request Field

Provides per-field error information when the submitted request does not satisfy validation constraints.

*This model accepts additional fields of type Object.*

## Structure

`InvalidRequestField`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Path` | `String` | Optional | Property path of the field in error. The element or attribute name is given in camel-case, with nested objects delimited by `.` (period).<br><br>If there are multiple distinct errors regarding a particular field, it may appear more than once. I.e., `field[path]` is not necessarily unique. | String getPath() | setPath(String path) |
| `Reason` | `String` | Optional | A descriptive reason why the field was invalid. This message is not localized and is not appropriate for user messaging. | String getReason() | setReason(String reason) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.InvalidRequestField;
import java.io.IOException;

InvalidRequestField invalidRequestField = new InvalidRequestField.Builder()
    .path("hosted")
    .reason("may not be null")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

