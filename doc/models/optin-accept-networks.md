
# Optin Accept Networks

A container element that allows the merchant to restrict which networks are permitted for this request.

- If omitted, all networks enabled on the merchant account will be allowed.

- If specified, only the networks listed and enabled for the merchant will be permitted.

*This model accepts additional fields of type Object.*

## Structure

`OptinAcceptNetworks`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Networks` | [`List<OptinNetwork>`](../../doc/models/optin-network.md) | Required | Specifies the set of networks to which the opt-in request is restricted.<br><br>**Constraints**: *Minimum Items*: `1`, *Maximum Items*: `2147483647` | List<OptinNetwork> getNetworks() | setNetworks(List<OptinNetwork> networks) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.OptinAcceptNetworks;
import com.boku.gbapi4stage.models.OptinNetwork;
import java.io.IOException;
import java.util.Arrays;

OptinAcceptNetworks optinAcceptNetworks = new OptinAcceptNetworks.Builder(
    Arrays.asList(
        new OptinNetwork.Builder()
            .id("id8")
            .mcc("mcc8")
            .mnc("mnc0")
            .name("name8")
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

