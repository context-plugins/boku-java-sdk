
# Client Call

Describes a HTTP call to be made from the client device via cellular data network as part of the opt-in.
If absent from an optin-info carrier-gw element, indicates that though carrier-gw is supported, the URL must be generated on a per-request basis via a call to `optin`.

*This model accepts additional fields of type Object.*

## Structure

`ClientCall`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Url` | `String` | Required | URL to be called, containing placeholders that must be replaced before using | String getUrl() | setUrl(String url) |
| `Method` | [`Method`](../../doc/models/method.md) | Optional | HTTP method to use for the call, usually 'GET' | Method getMethod() | setMethod(Method method) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.ClientCall;
import com.boku.gbapi4stage.models.Method;
import java.io.IOException;

ClientCall clientCall = new ClientCall.Builder(
    "url8"
)
.method(Method.GET)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

