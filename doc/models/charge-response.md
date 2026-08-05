
# Charge Response

'charge' Response - General Elements

*This model accepts additional fields of type Object.*

## Structure

`ChargeResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `MerchantTransactionId` | `String` | Required | Merchant-assigned transaction ID.<br><br>_***Boku recommends merchants send this ID for future reference.**_<br><br>**Constraints**: *Maximum Length*: `128` | String getMerchantTransactionId() | setMerchantTransactionId(String merchantTransactionId) |
| `OptinId` | `String` | Required | Boku-assigned consumer opt-in ID.<br><br>**Constraints**: *Maximum Length*: `24` | String getOptinId() | setOptinId(String optinId) |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `ChargeId` | `String` | Optional | Boku-generated unique ID for the charge.<br>If null, no charge was created (e.g., because the request was rejected).<br><br>**Constraints**: *Maximum Length*: `24` | String getChargeId() | setChargeId(String chargeId) |
| `ChargeStatus` | [`ChargeStatus`](../../doc/models/charge-status.md) | Optional | Status of the charge at the time this response was returned.<br><br>If 'in-progress' is returned, the charge call should be re-issued with the same request ID until a final status is reached.<br>If null, no charge was created (e.g., because the request was rejected). | ChargeStatus getChargeStatus() | setChargeStatus(ChargeStatus chargeStatus) |
| `Country` | `String` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `MerchantData` | `String` | Optional | Merchant-supplied metadata. | String getMerchantData() | setMerchantData(String merchantData) |
| `NetworkId` | `String` | Optional | Issuer's Network ID.<br><br>**Constraints**: *Maximum Length*: `10` | String getNetworkId() | setNetworkId(String networkId) |
| `SellerOfRecord` | [`SellerOfRecord`](../../doc/models/seller-of-record.md) | Optional | Optin and Charge Request API can be made for specific Seller of Record previously registered with Boku. | SellerOfRecord getSellerOfRecord() | setSellerOfRecord(SellerOfRecord sellerOfRecord) |
| `Settlement` | [`Settlement`](../../doc/models/settlement.md) | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Element containing settlement information about the original charge. | Settlement getSettlement() | setSettlement(Settlement settlement) |
| `Timestamp` | `String` | Optional | Time the request was received (format: 'YYYY-MM-DD hh:mm:ss').<br><br>All timestamps are in UTC.<br><br>**Constraints**: *Pattern*: `^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}$` | String getTimestamp() | setTimestamp(String timestamp) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.ChargeResponse;
import com.boku.gbapi4stage.models.ChargeStatus;
import com.boku.gbapi4stage.models.InvalidRequestField;
import com.boku.gbapi4stage.models.Result;
import com.boku.gbapi4stage.models.ResultStatus;
import java.io.IOException;
import java.util.Arrays;

ChargeResponse chargeResponse = new ChargeResponse.Builder(
    "gatewaymerchant",
    "1002008",
    "9002005",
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
.chargeId("b368363a00bbddbf794eba33")
.chargeStatus(ChargeStatus.SUCCESS)
.country("GB")
.merchantData("TY235g897qWs")
.networkId("gb-super")
.timestamp("2015-02-40 04:44:16")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

