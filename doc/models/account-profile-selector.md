
# Account Profile Selector

Account Profile Selector - General elements

*This model accepts additional fields of type Object.*

## Structure

`AccountProfileSelector`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Acr` | `String` | Optional | Issuer's charge token. | String getAcr() | setAcr(String acr) |
| `MerchantOptinId` | `String` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantOptinId() | setMerchantOptinId(String merchantOptinId) |
| `Msisdn` | `String` | Optional | Consumer's mobile phone number normalized into international MSISDN format: country code + mobile phone number | String getMsisdn() | setMsisdn(String msisdn) |
| `NetworkId` | `String` | Optional | Carrier payment method's Network ID. | String getNetworkId() | setNetworkId(String networkId) |
| `OptinId` | `String` | Optional | Boku-assigned unique opt-in ID. | String getOptinId() | setOptinId(String optinId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.AccountProfileSelector;
import java.io.IOException;

AccountProfileSelector accountProfileSelector = new AccountProfileSelector.Builder()
    .acr("")
    .merchantOptinId("merchant-optin-id6")
    .msisdn("15555551212")
    .networkId("my-network")
    .optinId("FAHVkwAAABNDTgAAAAAAAA")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

