
# Check Eligibility Response

'check-eligibility' Response - General Elements

*This model accepts additional fields of type Object.*

## Structure

`CheckEligibilityResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID. | String getMerchantId() | setMerchantId(String merchantId) |
| `OptinId` | `String` | Required | Boku-assigned consumer opt-in ID. | String getOptinId() | setOptinId(String optinId) |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `EligibilityStatus` | [`EligibilityStatus`](../../doc/models/eligibility-status.md) | Optional | Eligibility status of the consumer. Provided if result.status == OK. | EligibilityStatus getEligibilityStatus() | setEligibilityStatus(EligibilityStatus eligibilityStatus) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.CheckEligibilityResponse;
import com.boku.gbapi4stage.models.EligibilityStatus;
import com.boku.gbapi4stage.models.InvalidRequestField;
import com.boku.gbapi4stage.models.Result;
import com.boku.gbapi4stage.models.ResultStatus;
import java.io.IOException;
import java.util.Arrays;

CheckEligibilityResponse checkEligibilityResponse = new CheckEligibilityResponse.Builder(
    "merchant-id0",
    "optin-id4",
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
.eligibilityStatus(EligibilityStatus.NOTELIGIBLE)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

