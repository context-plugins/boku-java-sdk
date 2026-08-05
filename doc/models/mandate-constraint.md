
# Mandate Constraint

Defines transaction behavior constraints associated with a mandate. This field is used to specify conditions under which transactions may be processed.

Applicable only when `optin-purpose` is set to `standing-approval-mandate` or `subscription-mandate`and `optin-type` is set to `hosted`.

*This model accepts additional fields of type Object.*

## Structure

`MandateConstraint`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MandatePeriod` | [`MandatePeriod`](../../doc/models/mandate-period.md) | Required | Period over which the specified maximum amount will be enforced. | MandatePeriod getMandatePeriod() | setMandatePeriod(MandatePeriod mandatePeriod) |
| `MaxAmount` | `double` | Required | The maximum amount that can be processed per period. | double getMaxAmount() | setMaxAmount(double maxAmount) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.MandateConstraint;
import com.boku.gbapi4stage.models.MandatePeriod;
import java.io.IOException;

MandateConstraint mandateConstraint = new MandateConstraint.Builder(
    MandatePeriod.DAY,
    182.38D
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

