
# Register Seller of Record Request

*This model accepts additional fields of type Object.*

## Structure

`RegisterSellerOfRecordRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BusinessDetails` | [`BusinessDetails`](../../doc/models/business-details.md) | Required | Container element for business details | BusinessDetails getBusinessDetails() | setBusinessDetails(BusinessDetails businessDetails) |
| `Country` | `String` | Required | ISO 3166-1 alpha-2 country code where the seller of record is incorporated<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.BusinessDetails;
import com.boku.gbapi4stage.models.RegisterSellerOfRecordRequest;
import java.io.IOException;

RegisterSellerOfRecordRequest registerSellerOfRecordRequest = new RegisterSellerOfRecordRequest.Builder(
    new BusinessDetails.Builder(
        "business-address0",
        "business-contact-number4",
        "business-contact-person4",
        "business-legal-name6",
        "business-registration-number2",
        "doing-business-as6",
        "merchant-category-code8"
    )
    .businessCategory("business-category8")
    .businessUrl("business-url2")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    "country2",
    "merchant-id4",
    "merchant-request-id0"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

