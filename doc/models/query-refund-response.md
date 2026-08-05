
# Query Refund Response

*This model accepts additional fields of type Object.*

## Structure

`QueryRefundResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `Refund` | [`List<Refund>`](../../doc/models/refund.md) | Optional | Refund records wrapper. | List<Refund> getRefund() | setRefund(List<Refund> refund) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.InvalidRequestField;
import com.boku.gbapi4stage.models.QueryRefundResponse;
import com.boku.gbapi4stage.models.Refund;
import com.boku.gbapi4stage.models.RefundStatus;
import com.boku.gbapi4stage.models.RefundType;
import com.boku.gbapi4stage.models.Result;
import com.boku.gbapi4stage.models.ResultStatus;
import java.io.IOException;
import java.util.Arrays;

QueryRefundResponse queryRefundResponse = new QueryRefundResponse.Builder(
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
.refund(Arrays.asList(
        new Refund.Builder(
            "5iwtn63lxr7nv9s0r7atf7rt",
            "GB",
            "GBP",
            "gatewaymerchant",
            "refund-5iwtn63lxr7nv9s0r7atf7rt",
            "9002005",
            "gb-super",
            20,
            12.34D,
            "875662390484533248",
            RefundStatus.FAILED,
            new Result.Builder(
                "Internal operator Error",
                900,
                false,
                ResultStatus.ERROR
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
            .build(),
            "2019-06-18 10:37:19",
            RefundType.REFUND
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build(),
        new Refund.Builder(
            "5iwtn6ehbjjskyutzmembn2m",
            "GB",
            "GBP",
            "gatewaymerchant",
            "refund-5iwtn6ehbjjskyutzmembn2m",
            "9002006",
            "gb-super",
            20,
            5D,
            "875661634570289152",
            RefundStatus.SUCCESS,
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
            .build(),
            "2019-06-18 10:34:22",
            RefundType.REFUND
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ))
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

