
# Msisdn Network Request

*This model accepts additional fields of type Object.*

## Structure

`MsisdnNetworkRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Country` | `String` | Required | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `Msisdn` | `String` | Required | Consumer's mobile phone number.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `25` | String getMsisdn() | setMsisdn(String msisdn) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.MsisdnNetworkRequest;
import java.io.IOException;

MsisdnNetworkRequest msisdnNetworkRequest = new MsisdnNetworkRequest.Builder(
    "country6",
    "merchant-id0",
    "msisdn2"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

