
# Business Details

Container element for business details

*This model accepts additional fields of type Object.*

## Structure

`BusinessDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BusinessAddress` | `String` | Required | Address of this business. Please provide full address details<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getBusinessAddress() | setBusinessAddress(String businessAddress) |
| `BusinessContactNumber` | `String` | Required | Contact phone number of this business<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `20` | String getBusinessContactNumber() | setBusinessContactNumber(String businessContactNumber) |
| `BusinessContactPerson` | `String` | Required | Full name of point of contact for this business<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `100` | String getBusinessContactPerson() | setBusinessContactPerson(String businessContactPerson) |
| `BusinessLegalName` | `String` | Required | Legal name of business<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `100` | String getBusinessLegalName() | setBusinessLegalName(String businessLegalName) |
| `BusinessRegistrationNumber` | `String` | Required | A unique identifier and may be either a state tax ID number or a registered identification number<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getBusinessRegistrationNumber() | setBusinessRegistrationNumber(String businessRegistrationNumber) |
| `DoingBusinessAs` | `String` | Required | The name under which the business operates<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `100` | String getDoingBusinessAs() | setDoingBusinessAs(String doingBusinessAs) |
| `MerchantCategoryCode` | `String` | Required | 4 digit number used by to classify business by market segment<br><br>**Constraints**: *Maximum Length*: `4`, *Pattern*: `[\d]{4}` | String getMerchantCategoryCode() | setMerchantCategoryCode(String merchantCategoryCode) |
| `BusinessCategory` | `String` | Optional | Category of business<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `100` | String getBusinessCategory() | setBusinessCategory(String businessCategory) |
| `BusinessUrl` | `String` | Optional | Business website url<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `100` | String getBusinessUrl() | setBusinessUrl(String businessUrl) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.BusinessDetails;
import java.io.IOException;

BusinessDetails businessDetails = new BusinessDetails.Builder(
    "business-address2",
    "business-contact-number6",
    "business-contact-person6",
    "business-legal-name8",
    "business-registration-number4",
    "doing-business-as4",
    "merchant-category-code0"
)
.businessCategory("business-category0")
.businessUrl("business-url4")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

