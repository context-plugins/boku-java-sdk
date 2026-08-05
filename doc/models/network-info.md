
# Network Info

*This model accepts additional fields of type Object.*

## Structure

`NetworkInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Networks` | [`List<NetworkInfoNetwork>`](../../doc/models/network-info-network.md) | Required | - | List<NetworkInfoNetwork> getNetworks() | setNetworks(List<NetworkInfoNetwork> networks) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.MccMncMapping;
import com.boku.gbapi4stage.models.NetworkInfo;
import com.boku.gbapi4stage.models.NetworkInfoNetwork;
import com.boku.gbapi4stage.models.Status;
import java.io.IOException;
import java.util.Arrays;

NetworkInfo networkInfo = new NetworkInfo.Builder(
    Arrays.asList(
        new NetworkInfoNetwork.Builder(
            "country2",
            "id8",
            "name8"
        )
        .logo("logo6")
        .mccMncMappings(Arrays.asList(
                new MccMncMapping.Builder(
                    "mcc8",
                    "mnc0"
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build(),
                new MccMncMapping.Builder(
                    "mcc8",
                    "mnc0"
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build(),
                new MccMncMapping.Builder(
                    "mcc8",
                    "mnc0"
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            ))
        .paymentMethod("payment-method4")
        .status(Status.APPROVED)
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

