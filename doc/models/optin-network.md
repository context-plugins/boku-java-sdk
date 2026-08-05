
# Optin Network

Specifies the set of networks to which the opt-in request is restricted.

*This model accepts additional fields of type Object.*

## Structure

`OptinNetwork`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | Unique identifier for the network. | String getId() | setId(String id) |
| `Mcc` | `String` | Optional | Mobile country code (MCC) of the device, as defined by [ITU standards](http://en.wikipedia.org/wiki/Mobile_country_code). | String getMcc() | setMcc(String mcc) |
| `Mnc` | `String` | Optional | Mobile network code (MNC) of the device. | String getMnc() | setMnc(String mnc) |
| `Name` | `String` | Optional | Optional name for the network. Used only for debugging purposes; not stored or validated. | String getName() | setName(String name) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.OptinNetwork;
import java.io.IOException;

OptinNetwork optinNetwork = new OptinNetwork.Builder()
    .id("id0")
    .mcc("mcc0")
    .mnc("mnc2")
    .name("name0")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

