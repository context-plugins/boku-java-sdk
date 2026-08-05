
# Charge plus Optin Response

*This model accepts additional fields of type Object.*

## Structure

`ChargePlusOptinResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `MerchantTransactionId` | `String` | Required | Merchant-assigned transaction ID.<br><br>_***Boku recommends merchants send this ID for future reference**_<br><br>**Constraints**: *Maximum Length*: `128` | String getMerchantTransactionId() | setMerchantTransactionId(String merchantTransactionId) |
| `PaymentMethod` | `String` | Required | The payment method selected<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getPaymentMethod() | setPaymentMethod(String paymentMethod) |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `BankId` | `String` | Optional | The Boku Bank ID selected by the consumer.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getBankId() | setBankId(String bankId) |
| `ChargeId` | `String` | Optional | Boku-generated unique ID for the charge.<br>If null, no charge was created, e.g. because the request was rejected.<br><br>**Constraints**: *Maximum Length*: `24` | String getChargeId() | setChargeId(String chargeId) |
| `ChargeStatus` | [`ChargeStatus`](../../doc/models/charge-status.md) | Optional | Status of the charge at the time this response was returned.<br><br>If 'in-progress' is returned, the charge call should be re-issued with the same request ID until a final status is reached.<br>If null, no charge was created (e.g., because the request was rejected). | ChargeStatus getChargeStatus() | setChargeStatus(ChargeStatus chargeStatus) |
| `Country` | `String` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `Hosted` | [`ChargePlusOptinResponseHosted`](../../doc/models/charge-plus-optin-response-hosted.md) | Optional | - | ChargePlusOptinResponseHosted getHosted() | setHosted(ChargePlusOptinResponseHosted hosted) |
| `MerchantData` | `String` | Optional | Merchant-supplied metadata | String getMerchantData() | setMerchantData(String merchantData) |
| `OptinId` | `String` | Optional | Boku-assigned unique opt-in ID.<br><br>**Constraints**: *Maximum Length*: `24` | String getOptinId() | setOptinId(String optinId) |
| `OptinState` | [`OptinState`](../../doc/models/optin-state.md) | Optional | Gives the state of the opt-in at the time this response was returned | OptinState getOptinState() | setOptinState(OptinState optinState) |
| `SellerOfRecord` | [`SellerOfRecord`](../../doc/models/seller-of-record.md) | Optional | Optin and Charge Request API can be made for specific Seller of Record previously registered with Boku. | SellerOfRecord getSellerOfRecord() | setSellerOfRecord(SellerOfRecord sellerOfRecord) |
| `Timestamp` | `String` | Optional | Time request was received ("YYYY-MM-DD hh:mm:ss").<br><br>All timestamps are in UTC.<br><br>**Constraints**: *Pattern*: `^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}$` | String getTimestamp() | setTimestamp(String timestamp) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.ChargePlusOptinResponse;
import com.boku.gbapi4stage.models.ChargePlusOptinResponseHosted;
import com.boku.gbapi4stage.models.ChargeStatus;
import com.boku.gbapi4stage.models.InvalidRequestField;
import com.boku.gbapi4stage.models.OptinState;
import com.boku.gbapi4stage.models.OptinStatus;
import com.boku.gbapi4stage.models.Result;
import com.boku.gbapi4stage.models.ResultStatus;
import java.io.IOException;
import java.util.Arrays;

ChargePlusOptinResponse chargePlusOptinResponse = new ChargePlusOptinResponse.Builder(
    "gatewaymerchant",
    "1602044513536",
    "1602044514238",
    "superwallet",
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
.bankId("bank-id2")
.chargeId("6n2nmozqd4s0y485gh711o2z")
.chargeStatus(ChargeStatus.INPROGRESS)
.country("GB")
.hosted(new ChargePlusOptinResponseHosted.Builder(
        "https://www.superwallet.com/authorize"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.optinId("IVXecDoa2f6Y3oOqp1f7")
.optinState(new OptinState.Builder(
        "GB",
        OptinStatus.PENDINGVALIDATE
    )
    .issuerUniqueUserId("cc1c4f3")
    .networkId("gb-super")
    .build())
.timestamp("2020-10-06 21:22:01")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

