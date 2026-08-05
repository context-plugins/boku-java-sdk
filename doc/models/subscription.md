
# Subscription

*This model accepts additional fields of type Object.*

## Structure

`Subscription`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `IsSubscription` | `boolean` | Required | True if the charge is for a subscription, false otherwise | boolean getIsSubscription() | setIsSubscription(boolean isSubscription) |
| `Period` | [`Period`](../../doc/models/period.md) | Optional | The period of the subscription (at which interval the consumer is being charged) | Period getPeriod() | setPeriod(Period period) |
| `Renewal` | `Boolean` | Optional | False if this is the first charge in a subscription, true if the charge is a renewal (second period onwards) | Boolean getRenewal() | setRenewal(Boolean renewal) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.Period;
import com.boku.gbapi4stage.models.PeriodUnit;
import com.boku.gbapi4stage.models.Subscription;
import java.io.IOException;

Subscription subscription = new Subscription.Builder(
    true
)
.period(new Period.Builder(
        1,
        PeriodUnit.MONTH
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.renewal(true)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

