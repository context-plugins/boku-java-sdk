
# Charge

*This model accepts additional fields of type Object.*

## Structure

`Charge`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ChargeId` | `String` | Required | Boku-generated unique ID for the charge.<br><br>**Constraints**: *Maximum Length*: `24` | String getChargeId() | setChargeId(String chargeId) |
| `ChargeStatus` | [`ChargeStatus`](../../doc/models/charge-status.md) | Required | Status of the charge at the time this response was returned.<br><br>If 'in-progress' is returned, the charge call should be re-issued with the same request ID until a final status is reached.<br>If null, no charge was created (e.g., because the request was rejected). | ChargeStatus getChargeStatus() | setChargeStatus(ChargeStatus chargeStatus) |
| `Country` | `String` | Required | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `Currency` | `String` | Required | ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` | String getCurrency() | setCurrency(String currency) |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantItemDescription` | `String` | Required | A short purchase description that appears on the consumer bill.<br><br>**Constraints**: *Maximum Length*: `255` | String getMerchantItemDescription() | setMerchantItemDescription(String merchantItemDescription) |
| `MerchantTransactionId` | `String` | Required | Merchant-assigned transaction ID.<br><br>_***Boku recommends merchants send this ID for future reference**_<br><br>**Constraints**: *Maximum Length*: `128` | String getMerchantTransactionId() | setMerchantTransactionId(String merchantTransactionId) |
| `NetworkId` | `String` | Required | Issuer's Network ID.<br><br>**Constraints**: *Maximum Length*: `10` | String getNetworkId() | setNetworkId(String networkId) |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `Timestamp` | `String` | Required | Time original charge request was received ("YYYY-MM-DD hh:mm:ss").<br><br>All timestamps are in UTC.<br><br>**Constraints**: *Pattern*: `^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}$` | String getTimestamp() | setTimestamp(String timestamp) |
| `TotalAmount` | `double` | Required | Total amount charged or attempted to charge, including tax.<br><br>**Constraints**: `>= 0.001` | double getTotalAmount() | setTotalAmount(double totalAmount) |
| `IssuerTransactionReference` | `String` | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Issuer Transaction Reference | String getIssuerTransactionReference() | setIssuerTransactionReference(String issuerTransactionReference) |
| `IssuerUniqueUserId` | `String` | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Unique user ID provided by the payment provider. This value could be an ID that is not recognizable to the user.<br><br>**Constraints**: *Maximum Length*: `255` | String getIssuerUniqueUserId() | setIssuerUniqueUserId(String issuerUniqueUserId) |
| `MerchantData` | `String` | Optional | Merchant-supplied metadata | String getMerchantData() | setMerchantData(String merchantData) |
| `Reversal` | [`Reversal`](../../doc/models/reversal.md) | Optional | Contains information about the reversal status of this transaction.<br>If present, charge may be considered reversed. If not present, no reversal request has been received. | Reversal getReversal() | setReversal(Reversal reversal) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.Charge;
import com.boku.gbapi4stage.models.ChargeStatus;
import com.boku.gbapi4stage.models.InvalidRequestField;
import com.boku.gbapi4stage.models.Result;
import com.boku.gbapi4stage.models.ResultStatus;
import java.io.IOException;
import java.util.Arrays;

Charge charge = new Charge.Builder(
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
.issuerTransactionReference("issuer-transaction-reference6")
.issuerUniqueUserId("issuer-unique-user-id6")
.merchantData("merchant-data2")
.reversal(null)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

