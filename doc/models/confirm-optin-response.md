
# Confirm Optin Response

'confirm-optin' Response - General Elements

*This model accepts additional fields of type Object.*

## Structure

`ConfirmOptinResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `OptinType` | [`OptinType`](../../doc/models/optin-type.md) | Required | Specifies which method to use to perform the opt-in. | OptinType getOptinType() | setOptinType(OptinType optinType) |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `AccountProfile` | [`AccountProfile`](../../doc/models/account-profile.md) | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of<br>our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Returned if result.status == OK and the include-account-profile flag in the request is not explicitly set to false. | AccountProfile getAccountProfile() | setAccountProfile(AccountProfile accountProfile) |
| `OptinId` | `String` | Optional | Boku-assigned unique opt-in ID.<br><br>**Constraints**: *Maximum Length*: `24` | String getOptinId() | setOptinId(String optinId) |
| `OptinRequestId` | `String` | Optional | The merchant-assigned ID used as 'merchant-request-id' in the original opt-in call.<br><br>**Constraints**: *Maximum Length*: `50` | String getOptinRequestId() | setOptinRequestId(String optinRequestId) |
| `OptinState` | [`OptinState`](../../doc/models/optin-state.md) | Optional | Gives the state of the opt-in at the time this response was returned | OptinState getOptinState() | setOptinState(OptinState optinState) |
| `PaymentMethod` | `String` | Optional | The payment method selected.<br><br>**Constraints**: *Maximum Length*: `50` | String getPaymentMethod() | setPaymentMethod(String paymentMethod) |
| `Timestamp` | `String` | Optional | Time the request was received ('YYYY-MM-DD hh:mm:ss')<br><br>All timestamps are in UTC.<br><br>**Constraints**: *Pattern*: `^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}$` | String getTimestamp() | setTimestamp(String timestamp) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.ConfirmOptinResponse;
import com.boku.gbapi4stage.models.InvalidRequestField;
import com.boku.gbapi4stage.models.OptinState;
import com.boku.gbapi4stage.models.OptinStatus;
import com.boku.gbapi4stage.models.OptinType;
import com.boku.gbapi4stage.models.Result;
import com.boku.gbapi4stage.models.ResultStatus;
import java.io.IOException;
import java.util.Arrays;

ConfirmOptinResponse confirmOptinResponse = new ConfirmOptinResponse.Builder(
    "gatewaymerchant",
    "1002004",
    OptinType.HOSTED,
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
.accountProfile(null)
.optinId("IVXecDoa2f6Y3oOqp1f7")
.optinRequestId("1002001")
.optinState(new OptinState.Builder(
        "GB",
        OptinStatus.ACTIVE
    )
    .accountIdentifier("te****st@boku.com")
    .issuerUniqueUserId("cc1c4f3")
    .msisdn("msisdn8")
    .msisdnTail("msisdn-tail4")
    .networkId("gb-super")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.paymentMethod("superwallet")
.timestamp("2015-02-40 04:44:16")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

