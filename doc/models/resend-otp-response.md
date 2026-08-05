
# Resend Otp Response

'resend-otp' Response

*This model accepts additional fields of type Object.*

## Structure

`ResendOtpResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID. | String getMerchantId() | setMerchantId(String merchantId) |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `MerchantRequestId` | `String` | Optional | Merchant-assigned unique request id. Required if provided in request. | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `OptinId` | `String` | Optional | Boku-assigned unique opt-in id. Required if the opt-in exists. | String getOptinId() | setOptinId(String optinId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.InvalidRequestField;
import com.boku.gbapi4stage.models.ResendOtpResponse;
import com.boku.gbapi4stage.models.Result;
import com.boku.gbapi4stage.models.ResultStatus;
import java.io.IOException;
import java.util.Arrays;

ResendOtpResponse resendOtpResponse = new ResendOtpResponse.Builder(
    "my-merchant",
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
.merchantRequestId("ktl54fd96534")
.optinId("543798789")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

