
# Register Payment Method Request

*This model accepts additional fields of type Object.*

## Structure

`RegisterPaymentMethodRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Country` | `String` | Required | ISO 3166-1 alpha-2 country code where the payment method should be registered<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `SellerOfRecord` | [`SellerOfRecord`](../../doc/models/seller-of-record.md) | Required | Optin and Charge Request API can be made for specific Seller of Record previously registered with Boku. | SellerOfRecord getSellerOfRecord() | setSellerOfRecord(SellerOfRecord sellerOfRecord) |
| `NetworkId` | `String` | Optional | Issuer's network ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `10` | String getNetworkId() | setNetworkId(String networkId) |
| `NotificationUrl` | `String` | Optional | Supplies the URL for Boku to send a notification once the payment method registration reaches a final state.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getNotificationUrl() | setNotificationUrl(String notificationUrl) |
| `PaymentMethod` | `String` | Optional | The payment method to be registered. Each Local Payment Method provider will be its own payment method. A list of available values will be provided on demand.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `100` | String getPaymentMethod() | setPaymentMethod(String paymentMethod) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.RegisterPaymentMethodRequest;
import com.boku.gbapi4stage.models.SellerOfRecord;
import java.io.IOException;

RegisterPaymentMethodRequest registerPaymentMethodRequest = new RegisterPaymentMethodRequest.Builder(
    "country0",
    "merchant-id6",
    "merchant-request-id2",
    new SellerOfRecord.Builder(
        "73tdolramou0m6jnqyb6pkk3"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.networkId("network-id2")
.notificationUrl("notification-url2")
.paymentMethod("payment-method6")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

