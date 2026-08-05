
# Register Seller of Record Response

*This model accepts additional fields of type Object.*

## Structure

`RegisterSellerOfRecordResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `Country` | `String` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `MerchantId` | `String` | Optional | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Optional | Merchant-assigned unique request ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `SellerOfRecordId` | `String` | Optional | Boku-generated ID associated with seller of record. This ID will be used in subsequent requests.<br><br>**Constraints**: *Maximum Length*: `50` | String getSellerOfRecordId() | setSellerOfRecordId(String sellerOfRecordId) |
| `SellerOfRecordStatus` | [`SellerOfRecordStatus`](../../doc/models/seller-of-record-status.md) | Optional | The status of Seller Of Record | SellerOfRecordStatus getSellerOfRecordStatus() | setSellerOfRecordStatus(SellerOfRecordStatus sellerOfRecordStatus) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.InvalidRequestField;
import com.boku.gbapi4stage.models.RegisterSellerOfRecordResponse;
import com.boku.gbapi4stage.models.Result;
import com.boku.gbapi4stage.models.ResultStatus;
import com.boku.gbapi4stage.models.SellerOfRecordStatus;
import java.io.IOException;
import java.util.Arrays;

RegisterSellerOfRecordResponse registerSellerOfRecordResponse = new RegisterSellerOfRecordResponse.Builder(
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
.country("country0")
.merchantId("merchant-id6")
.merchantRequestId("merchant-request-id8")
.sellerOfRecordId("seller-of-record-id0")
.sellerOfRecordStatus(SellerOfRecordStatus.REJECTED)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

