
# Result

The 'result' element is defined in every response type. It is used to convey the outcome of an API request.

*This model accepts additional fields of type Object.*

## Structure

`Result`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Message` | `String` | Required | Description of the reason code | String getMessage() | setMessage(String message) |
| `ReasonCode` | `int` | Required | Provides additional information for the status | int getReasonCode() | setReasonCode(int reasonCode) |
| `Retriable` | `boolean` | Required | **true** if the request can be retried; **false** otherwise | boolean getRetriable() | setRetriable(boolean retriable) |
| `Status` | [`ResultStatus`](../../doc/models/result-status.md) | Required | The status of the operation | ResultStatus getStatus() | setStatus(ResultStatus status) |
| `InvalidRequestFields` | [`List<InvalidRequestField>`](../../doc/models/invalid-request-field.md) | Optional | - | List<InvalidRequestField> getInvalidRequestFields() | setInvalidRequestFields(List<InvalidRequestField> invalidRequestFields) |
| `RetryDelay` | `Integer` | Optional | Minimum milliseconds to delay before re-trying request | Integer getRetryDelay() | setRetryDelay(Integer retryDelay) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.InvalidRequestField;
import com.boku.gbapi4stage.models.Result;
import com.boku.gbapi4stage.models.ResultStatus;
import java.io.IOException;
import java.util.Arrays;

Result result = new Result.Builder(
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
.build();
```

