
# Cancel Optin Response

'cancel-optin' Response - General Elements

*This model accepts additional fields of type Object.*

## Structure

`CancelOptinResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned request ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `OptinId` | `String` | Required | Boku-assigned unique opt-in ID for the consumer.<br><br>**Constraints**: *Maximum Length*: `24` | String getOptinId() | setOptinId(String optinId) |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `OptinState` | [`OptinState`](../../doc/models/optin-state.md) | Optional | Gives the state of the opt-in at the time this response was returned | OptinState getOptinState() | setOptinState(OptinState optinState) |
| `OptinType` | [`OptinType`](../../doc/models/optin-type.md) | Optional | Specifies which method to use to perform the opt-in. | OptinType getOptinType() | setOptinType(OptinType optinType) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.CancelOptinResponse;
import com.boku.gbapi4stage.models.InvalidRequestField;
import com.boku.gbapi4stage.models.OptinState;
import com.boku.gbapi4stage.models.OptinStatus;
import com.boku.gbapi4stage.models.OptinType;
import com.boku.gbapi4stage.models.Result;
import com.boku.gbapi4stage.models.ResultStatus;
import java.io.IOException;
import java.util.Arrays;

CancelOptinResponse cancelOptinResponse = new CancelOptinResponse.Builder(
    "gatewaymerchant",
    "1002006",
    "IVXecDoa2f6Y3oOqp1f7",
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
.optinState(new OptinState.Builder(
        "GB",
        OptinStatus.CLOSED
    )
    .accountIdentifier("account-identifier2")
    .issuerUniqueUserId("issuer-unique-user-id4")
    .msisdn("msisdn8")
    .msisdnTail("msisdn-tail4")
    .networkId("gb-super")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.optinType(OptinType.HOSTED)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

