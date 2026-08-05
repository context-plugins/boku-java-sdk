
# Register Payment Method Response

*This model accepts additional fields of type Object.*

## Structure

`RegisterPaymentMethodResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PaymentMethodRegistrationId` | `String` | Required | Boku-assigned unique ID for payment method registration. | String getPaymentMethodRegistrationId() | setPaymentMethodRegistrationId(String paymentMethodRegistrationId) |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `Country` | `String` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `MerchantId` | `String` | Optional | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Optional | Merchant-assigned unique request ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `PaymentMethod` | `String` | Optional | The payment method to be registered. Each Local Payment Method provider will be its own payment method. A list of available values will be provided on demand.<br><br>**Constraints**: *Maximum Length*: `100` | String getPaymentMethod() | setPaymentMethod(String paymentMethod) |
| `PaymentMethodStatus` | [`PaymentMethodStatus`](../../doc/models/payment-method-status.md) | Optional | The status of Payment Method | PaymentMethodStatus getPaymentMethodStatus() | setPaymentMethodStatus(PaymentMethodStatus paymentMethodStatus) |
| `SellerOfRecordId` | `String` | Optional | Boku-generated ID associated with seller of record.<br><br>**Constraints**: *Maximum Length*: `50` | String getSellerOfRecordId() | setSellerOfRecordId(String sellerOfRecordId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.InvalidRequestField;
import com.boku.gbapi4stage.models.PaymentMethodStatus;
import com.boku.gbapi4stage.models.RegisterPaymentMethodResponse;
import com.boku.gbapi4stage.models.Result;
import com.boku.gbapi4stage.models.ResultStatus;
import java.io.IOException;
import java.util.Arrays;

RegisterPaymentMethodResponse registerPaymentMethodResponse = new RegisterPaymentMethodResponse.Builder(
    "payment-method-registration-id0",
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
.country("country6")
.merchantId("merchant-id0")
.merchantRequestId("merchant-request-id6")
.paymentMethod("payment-method0")
.paymentMethodStatus(PaymentMethodStatus.REJECTED)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

