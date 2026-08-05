
# Network Info Network

*This model accepts additional fields of type Object.*

## Structure

`NetworkInfoNetwork`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Country` | `String` | Required | - | String getCountry() | setCountry(String country) |
| `Id` | `String` | Required | - | String getId() | setId(String id) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Logo` | `String` | Optional | - | String getLogo() | setLogo(String logo) |
| `MccMncMappings` | [`List<MccMncMapping>`](../../doc/models/mcc-mnc-mapping.md) | Optional | - | List<MccMncMapping> getMccMncMappings() | setMccMncMappings(List<MccMncMapping> mccMncMappings) |
| `PaymentMethod` | `String` | Optional | - | String getPaymentMethod() | setPaymentMethod(String paymentMethod) |
| `Status` | [`Status`](../../doc/models/status.md) | Optional | - | Status getStatus() | setStatus(Status status) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.MccMncMapping;
import com.boku.gbapi4stage.models.NetworkInfoNetwork;
import com.boku.gbapi4stage.models.Status;
import java.io.IOException;
import java.util.Arrays;

NetworkInfoNetwork networkInfoNetwork = new NetworkInfoNetwork.Builder(
    "country8",
    "id4",
    "name4"
)
.logo("logo0")
.mccMncMappings(Arrays.asList(
        new MccMncMapping.Builder(
            "mcc8",
            "mnc0"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ))
.paymentMethod("payment-method8")
.status(Status.PENDING)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

