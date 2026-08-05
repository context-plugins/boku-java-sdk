
# Validate Optin Response

'validate-optin' Response - General Elements

*This model accepts additional fields of type Object.*

## Structure

`ValidateOptinResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `OptinId` | `String` | Optional | Boku-assigned unique opt-in ID.<br><br>**Constraints**: *Maximum Length*: `24` | String getOptinId() | setOptinId(String optinId) |
| `OptinRequestId` | `String` | Optional | The merchant-assigned ID used as `merchant-request-id` in the original opt-in call.<br><br>**Constraints**: *Maximum Length*: `50` | String getOptinRequestId() | setOptinRequestId(String optinRequestId) |
| `OptinState` | [`OptinState`](../../doc/models/optin-state.md) | Optional | Gives the state of the opt-in at the time this response was returned | OptinState getOptinState() | setOptinState(OptinState optinState) |
| `OptinType` | [`OptinType`](../../doc/models/optin-type.md) | Optional | Specifies which method to use to perform the opt-in. | OptinType getOptinType() | setOptinType(OptinType optinType) |
| `PaymentMethod` | `String` | Optional | The payment method selected<br><br>**Constraints**: *Maximum Length*: `50` | String getPaymentMethod() | setPaymentMethod(String paymentMethod) |
| `PriorOptin` | `Boolean` | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Indicates whether the user associated with the optinId has completed an optin within the past 3 months. Returned only when the merchant feature is enabled. When enabled, issuer-user-unique-identifier is omitted from the response. | Boolean getPriorOptin() | setPriorOptin(Boolean priorOptin) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.InvalidRequestField;
import com.boku.gbapi4stage.models.OptinState;
import com.boku.gbapi4stage.models.OptinStatus;
import com.boku.gbapi4stage.models.OptinType;
import com.boku.gbapi4stage.models.Result;
import com.boku.gbapi4stage.models.ResultStatus;
import com.boku.gbapi4stage.models.ValidateOptinResponse;
import java.io.IOException;
import java.util.Arrays;

ValidateOptinResponse validateOptinResponse = new ValidateOptinResponse.Builder(
    "gatewaymerchant",
    "2032405",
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
.optinId("IVXecDoa2f6Y3oOqp1f7")
.optinRequestId("optin-request-id2")
.optinState(new OptinState.Builder(
        "GB",
        OptinStatus.PENDINGCONFIRM
    )
    .accountIdentifier("te****st@boku.com")
    .issuerUniqueUserId("cc1c4f3")
    .msisdn("msisdn8")
    .msisdnTail("msisdn-tail4")
    .networkId("gb-super")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.optinType(OptinType.HOSTED)
.paymentMethod("superwallet")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

