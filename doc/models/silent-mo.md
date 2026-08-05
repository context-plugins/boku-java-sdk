
# Silent Mo

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

Indicates that this network supports "silent MO" based opt-in verification, and gives instructions on the MO to send.

*This model accepts additional fields of type Object.*

## Structure

`SilentMo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `SendSms` | [`SendSms`](../../doc/models/send-sms.md) | Required | Describes an SMS to be sent from the client device. | SendSms getSendSms() | setSendSms(SendSms sendSms) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.SendSms;
import com.boku.gbapi4stage.models.SilentMo;
import java.io.IOException;

SilentMo silentMo = new SilentMo.Builder(
    new SendSms.Builder()
        .destination("destination6")
        .value("value0")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

