
# Send Sms

Describes an SMS to be sent from the client device.

*This model accepts additional fields of type Object.*

## Structure

`SendSms`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Destination` | `String` | Optional | Destination address (short-code or phone number) to send the message to | String getDestination() | setDestination(String destination) |
| `Value` | `String` | Optional | Body of the message to be sent, containing placeholders that must be replaced before using | String getValue() | setValue(String value) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.SendSms;
import java.io.IOException;

SendSms sendSms = new SendSms.Builder()
    .destination("destination0")
    .value("value6")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

