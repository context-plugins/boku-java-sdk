
# Optin Info Optin Types

Container element for each of the individual optin-type specific elements

*This model accepts additional fields of type Object.*

## Structure

`OptinInfoOptinTypes`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CarrierGw` | [`CarrierGw`](../../doc/models/carrier-gw.md) | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Indicates that this network supports some kind of "carrier gateway" based opt-in verification, and gives instructions on how to do so. | CarrierGw getCarrierGw() | setCarrierGw(CarrierGw carrierGw) |
| `Hosted` | `Object` | Optional | Indicates that this network supports hosted opt-in verification. | Object getHosted() | setHosted(Object hosted) |
| `Otp` | `Object` | Optional | Indicates that this network supports OTP based opt-in verification. Element contents reserved for future metadata relating to this opt-in method. | Object getOtp() | setOtp(Object otp) |
| `SilentMo` | [`SilentMo`](../../doc/models/silent-mo.md) | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Indicates that this network supports "silent MO" based opt-in verification, and gives instructions on the MO to send. | SilentMo getSilentMo() | setSilentMo(SilentMo silentMo) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.CarrierGw;
import com.boku.gbapi4stage.models.ClientCall;
import com.boku.gbapi4stage.models.Method;
import com.boku.gbapi4stage.models.OptinInfoOptinTypes;
import com.boku.gbapi4stage.models.SendSms;
import com.boku.gbapi4stage.models.SilentMo;
import java.io.IOException;

OptinInfoOptinTypes optinInfoOptinTypes = new OptinInfoOptinTypes.Builder()
    .carrierGw(new CarrierGw.Builder(
        new ClientCall.Builder(
            "url0"
        )
        .method(Method.GET)
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
    .hosted(ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .otp(ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .silentMo(new SilentMo.Builder(
        new SendSms.Builder()
            .destination("destination6")
            .value("value0")
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

