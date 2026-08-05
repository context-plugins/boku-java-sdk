
# Query Charge Response

*This model accepts additional fields of type Object.*

## Structure

`QueryChargeResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `Charges` | [`List<Charge>`](../../doc/models/charge.md) | Optional | - | List<Charge> getCharges() | setCharges(List<Charge> charges) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.Charge;
import com.boku.gbapi4stage.models.ChargeStatus;
import com.boku.gbapi4stage.models.InvalidRequestField;
import com.boku.gbapi4stage.models.QueryChargeResponse;
import com.boku.gbapi4stage.models.Result;
import com.boku.gbapi4stage.models.ResultStatus;
import java.io.IOException;
import java.util.Arrays;

QueryChargeResponse queryChargeResponse = new QueryChargeResponse.Builder(
    new Result.Builder(
        "Found 1 result(s)",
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
.charges(Arrays.asList(
        new Charge.Builder(
            "b368363a00bbddbf794eba33",
            ChargeStatus.SUCCESS,
            "GB",
            "GBP",
            "gatewaymerchant",
            "Puzzle game",
            "9002005",
            "gb-super",
            new Result.Builder(
                "Operation successful",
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
            "2015-02-40 04:44:16",
            12.34D
        )
        .issuerTransactionReference("issuer-transaction-reference4")
        .issuerUniqueUserId("issuer-unique-user-id6")
        .merchantData("merchant-data0")
        .reversal(null)
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ))
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

