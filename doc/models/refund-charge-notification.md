
# Refund Charge Notification

*This model accepts additional fields of type Object.*

## Structure

`RefundChargeNotification`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Send` | `boolean` | Required | Flag to indicate if a notification should be sent for this refund.<br><br>**Default**: `false` | boolean getSend() | setSend(boolean send) |
| `Url` | `String` | Optional | Supplies the URL for Boku to send a notification once the refund is complete.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `2147483647` | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.RefundChargeNotification;
import java.io.IOException;

RefundChargeNotification refundChargeNotification = new RefundChargeNotification.Builder(
    true
)
.url("https://www.boku.com/notify")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

