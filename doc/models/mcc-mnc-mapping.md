
# Mcc Mnc Mapping

*This model accepts additional fields of type Object.*

## Structure

`MccMncMapping`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Mcc` | `String` | Required | - | String getMcc() | setMcc(String mcc) |
| `Mnc` | `String` | Required | - | String getMnc() | setMnc(String mnc) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.MccMncMapping;
import java.io.IOException;

MccMncMapping mccMncMapping = new MccMncMapping.Builder(
    "mcc4",
    "mnc4"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

