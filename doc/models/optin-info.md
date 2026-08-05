
# Optin Info

'optin-info' Response

*This model accepts additional fields of type Object.*

## Structure

`OptinInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `OptinNetworks` | [`List<OptinInfoOptinNetwork>`](../../doc/models/optin-info-optin-network.md) | Optional | A list of all supported opt-in methods on a per-network basis. | List<OptinInfoOptinNetwork> getOptinNetworks() | setOptinNetworks(List<OptinInfoOptinNetwork> optinNetworks) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.CarrierGw;
import com.boku.gbapi4stage.models.ClientCall;
import com.boku.gbapi4stage.models.InvalidRequestField;
import com.boku.gbapi4stage.models.Method;
import com.boku.gbapi4stage.models.OptinInfo;
import com.boku.gbapi4stage.models.OptinInfoOptinNetwork;
import com.boku.gbapi4stage.models.OptinInfoOptinTypes;
import com.boku.gbapi4stage.models.Result;
import com.boku.gbapi4stage.models.ResultStatus;
import com.boku.gbapi4stage.models.SendSms;
import com.boku.gbapi4stage.models.SilentMo;
import java.io.IOException;
import java.util.Arrays;

OptinInfo optinInfo = new OptinInfo.Builder(
    new Result.Builder(
        "Operation Successful",
        0,
        false,
        ResultStatus.OK
    )
    .invalidRequestFields(Arrays.asList(
            new InvalidRequestField.Builder()
                .path("path0")
                .reason("reason2")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
        ))
    .retryDelay(68)
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.optinNetworks(Arrays.asList(
        new OptinInfoOptinNetwork.Builder(
            new OptinInfoOptinTypes.Builder()
                .carrierGw(new CarrierGw.Builder(
                    new ClientCall.Builder(
                        "http://example.com"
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
                        .destination("1234")
                        .value("value0")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build()
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build())
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
        )
        .id("my-network-1")
        .paymentMethod("payment-method4")
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build(),
        new OptinInfoOptinNetwork.Builder(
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
        .id("my-network-2")
        .paymentMethod("payment-method4")
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ))
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

