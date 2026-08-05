
# Period

The period of the subscription (at which interval the consumer is being charged)

*This model accepts additional fields of type Object.*

## Structure

`Period`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Count` | `int` | Required | The count of units in the period<br><br>**Constraints**: `>= 1` | int getCount() | setCount(int count) |
| `Unit` | [`PeriodUnit`](../../doc/models/period-unit.md) | Required | A period is comprised of a unit of time (day, week, month, year) and a count (how many units per period).<br><br>For example, to define a "3 month" period one would set the unit as "month" and the count as "3". | PeriodUnit getUnit() | setUnit(PeriodUnit unit) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.Period;
import com.boku.gbapi4stage.models.PeriodUnit;
import java.io.IOException;

Period period = new Period.Builder(
    1,
    PeriodUnit.MONTH
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

