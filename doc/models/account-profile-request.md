
# Account Profile Request

'account-profile-request' Request general elements

*This model accepts additional fields of type Object.*

## Structure

`AccountProfileRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Country` | `String` | Required | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `Selectors` | [`List<AccountProfileSelector>`](../../doc/models/account-profile-selector.md) | Required | Container element for a list of account profile selectors.<br><br>**Constraints**: *Minimum Items*: `1`, *Maximum Items*: `30` | List<AccountProfileSelector> getSelectors() | setSelectors(List<AccountProfileSelector> selectors) |
| `IncludeCarrierData` | `Boolean` | Optional | true (default) to include carrier profile data in the response; false only include data local to Boku | Boolean getIncludeCarrierData() | setIncludeCarrierData(Boolean includeCarrierData) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.AccountProfileRequest;
import com.boku.gbapi4stage.models.AccountProfileSelector;
import java.io.IOException;
import java.util.Arrays;

AccountProfileRequest accountProfileRequest = new AccountProfileRequest.Builder(
    "GB",
    "gatewaymerchant",
    Arrays.asList(
        new AccountProfileSelector.Builder()
            .acr("acr0")
            .merchantOptinId("merchant-optin-id8")
            .msisdn("msisdn2")
            .networkId("network-id4")
            .optinId("535763050955802561:US")
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
        new AccountProfileSelector.Builder()
            .acr("acr0")
            .merchantOptinId("merchant-optin-id8")
            .msisdn("msisdn2")
            .networkId("network-id4")
            .optinId("535763059545737153:US")
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
    )
)
.includeCarrierData(true)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

