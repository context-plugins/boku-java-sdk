
# Carrier Gw

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

Indicates that this network supports some kind of "carrier gateway" based opt-in verification, and gives instructions on how to do so.

*This model accepts additional fields of type Object.*

## Structure

`CarrierGw`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ClientCall` | [`ClientCall`](../../doc/models/client-call.md) | Required | Describes a HTTP call to be made from the client device via cellular data network as part of the opt-in.<br>If absent from an optin-info carrier-gw element, indicates that though carrier-gw is supported, the URL must be generated on a per-request basis via a call to `optin`. | ClientCall getClientCall() | setClientCall(ClientCall clientCall) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.CarrierGw;
import com.boku.gbapi4stage.models.ClientCall;
import com.boku.gbapi4stage.models.Method;
import java.io.IOException;

CarrierGw carrierGw = new CarrierGw.Builder(
    new ClientCall.Builder(
        "url0"
    )
    .method(Method.GET)
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

