
# Reversal

Contains information about the reversal status of this transaction.
If present, charge may be considered reversed. If not present, no reversal request has been received.

*This model accepts additional fields of type Object.*

## Structure

`Reversal`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ReversalId` | `String` | Required | Boku-assigned reversal ID allocated at the time of the original reversal request<br><br>**Constraints**: *Maximum Length*: `24` | String getReversalId() | setReversalId(String reversalId) |
| `Timestamp` | `String` | Required | Time original reverse-charge request was received ("YYYY-MM-DD hh:mm:ss").<br><br>All timestamps are in UTC.<br><br>**Constraints**: *Pattern*: `^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}$` | String getTimestamp() | setTimestamp(String timestamp) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.Reversal;
import java.io.IOException;

Reversal reversal = new Reversal.Builder(
    "tRtbIVXyXVIbtRtytRt",
    "2015-02-40 04:44:16"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

