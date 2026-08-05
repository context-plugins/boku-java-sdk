
# Optin Info Optin Network

An opt-in method

*This model accepts additional fields of type Object.*

## Structure

`OptinInfoOptinNetwork`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OptinTypes` | [`OptinInfoOptinTypes`](../../doc/models/optin-info-optin-types.md) | Required | Container element for each of the individual optin-type specific elements | OptinInfoOptinTypes getOptinTypes() | setOptinTypes(OptinInfoOptinTypes optinTypes) |
| `Id` | `String` | Optional | - | String getId() | setId(String id) |
| `PaymentMethod` | `String` | Optional | - | String getPaymentMethod() | setPaymentMethod(String paymentMethod) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.CarrierGw;
import com.boku.gbapi4stage.models.ClientCall;
import com.boku.gbapi4stage.models.Method;
import com.boku.gbapi4stage.models.OptinInfoOptinNetwork;
import com.boku.gbapi4stage.models.OptinInfoOptinTypes;
import com.boku.gbapi4stage.models.SendSms;
import com.boku.gbapi4stage.models.SilentMo;
import java.io.IOException;

OptinInfoOptinNetwork optinInfoOptinNetwork = new OptinInfoOptinNetwork.Builder(
    new OptinInfoOptinTypes.Builder()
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
        .build()
)
.id("id4")
.paymentMethod("payment-method8")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

