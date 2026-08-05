
# Verify Device Response

'verify-device' Response - General Elements

*This model accepts additional fields of type Object.*

## Structure

`VerifyDeviceResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `MerchantId` | `String` | Optional | Boku-assigned merchant ID. Provided if result.status == OK. | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Optional | Merchant-assigned request ID. | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `OptinId` | `String` | Optional | Boku-assigned consumer opt-in ID. Provided if result.status == OK. | String getOptinId() | setOptinId(String optinId) |
| `VerifySessionId` | `Long` | Optional | Boku-assigned device verification session ID. Provided if result.status == OK. | Long getVerifySessionId() | setVerifySessionId(Long verifySessionId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.InvalidRequestField;
import com.boku.gbapi4stage.models.Result;
import com.boku.gbapi4stage.models.ResultStatus;
import com.boku.gbapi4stage.models.VerifyDeviceResponse;
import java.io.IOException;
import java.util.Arrays;

VerifyDeviceResponse verifyDeviceResponse = new VerifyDeviceResponse.Builder(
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
.merchantId("merchant-id8")
.merchantRequestId("merchant-request-id2")
.optinId("optin-id2")
.verifySessionId(88L)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

