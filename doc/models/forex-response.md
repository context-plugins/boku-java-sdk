
# Forex Response

*This model accepts additional fields of type Object.*

## Structure

`ForexResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `ExchangeRate` | `Double` | Optional | Latest available foreign exchange rate between source and destination currency. | Double getExchangeRate() | setExchangeRate(Double exchangeRate) |
| `From` | `String` | Optional | Source ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` | String getFrom() | setFrom(String from) |
| `To` | `String` | Optional | Destination ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` | String getTo() | setTo(String to) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.ForexResponse;
import com.boku.gbapi4stage.models.InvalidRequestField;
import com.boku.gbapi4stage.models.Result;
import com.boku.gbapi4stage.models.ResultStatus;
import java.io.IOException;
import java.util.Arrays;

ForexResponse forexResponse = new ForexResponse.Builder(
    "merchant-id4",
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
.exchangeRate(159.58D)
.from("from4")
.to("to8")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

