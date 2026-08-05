
# Refund Charge Response

'refund-charge' Response - General Elements

*This model accepts additional fields of type Object.*

## Structure

`RefundChargeResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ChargeId` | `String` | Required | ID of the charge being refunded<br><br>**Constraints**: *Maximum Length*: `24` | String getChargeId() | setChargeId(String chargeId) |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned request ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `Country` | `String` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `NetworkId` | `String` | Optional | Issuer's Network ID.<br><br>**Constraints**: *Maximum Length*: `10` | String getNetworkId() | setNetworkId(String networkId) |
| `RefundId` | `String` | Optional | Boku-assigned refund ID<br>If null, no refund was created, e.g. because the request was rejected.<br><br>**Constraints**: *Maximum Length*: `24` | String getRefundId() | setRefundId(String refundId) |
| `RefundStatus` | [`RefundStatus`](../../doc/models/refund-status.md) | Optional | Status of the refund at the time this response was returned.<br><br>If 'in-progress' is returned, the refund call should be re-issued with the same request ID until a final status is reached.<br>If null, no refund was created, e.g. because the request was rejected. | RefundStatus getRefundStatus() | setRefundStatus(RefundStatus refundStatus) |
| `Settlement` | [`Settlement`](../../doc/models/settlement.md) | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Element containing settlement information about the original charge. | Settlement getSettlement() | setSettlement(Settlement settlement) |
| `Timestamp` | `String` | Optional | Time request was received ("YYYY-MM-DD hh:mm:ss").<br><br>All timestamps are in UTC.<br><br>**Constraints**: *Pattern*: `^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}$` | String getTimestamp() | setTimestamp(String timestamp) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.InvalidRequestField;
import com.boku.gbapi4stage.models.RefundChargeResponse;
import com.boku.gbapi4stage.models.RefundStatus;
import com.boku.gbapi4stage.models.Result;
import com.boku.gbapi4stage.models.ResultStatus;
import com.boku.gbapi4stage.models.Settlement;
import java.io.IOException;
import java.util.Arrays;

RefundChargeResponse refundChargeResponse = new RefundChargeResponse.Builder(
    "b368363a00bbddbf794eba33",
    "gatewaymerchant",
    "1002009",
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
.country("GB")
.networkId("gb-super")
.refundId("XVIbtRtytRtbIVX")
.refundStatus(RefundStatus.SUCCESS)
.settlement(new Settlement.Builder()
        .accountId("account-id2")
        .currency("currency2")
        .exchangeRate(221.16D)
        .grossMerchantAmount(26.12D)
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
.timestamp("2015-02-40 04:44:16")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

