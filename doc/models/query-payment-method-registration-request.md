
# Query Payment Method Registration Request

*This model accepts additional fields of type Object.*

## Structure

`QueryPaymentMethodRegistrationRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Country` | `String` | Required | ISO 3166-1 alpha-2 country code where the payment method should be registered<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `PaymentMethod` | `String` | Required | The payment method to be registered. Each Local Payment Method provider will be its own payment method. A list of available values will be provided on demand.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `100` | String getPaymentMethod() | setPaymentMethod(String paymentMethod) |
| `SellerOfRecord` | [`SellerOfRecord`](../../doc/models/seller-of-record.md) | Required | Optin and Charge Request API can be made for specific Seller of Record previously registered with Boku. | SellerOfRecord getSellerOfRecord() | setSellerOfRecord(SellerOfRecord sellerOfRecord) |
| `NetworkId` | `String` | Optional | Issuer's network ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `10` | String getNetworkId() | setNetworkId(String networkId) |
| `PaymentMethodRegistrationId` | `String` | Optional | Boku-assigned unique ID for payment method registration.<br><br>**Constraints**: *Pattern*: `^\d+$` | String getPaymentMethodRegistrationId() | setPaymentMethodRegistrationId(String paymentMethodRegistrationId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.QueryPaymentMethodRegistrationRequest;
import com.boku.gbapi4stage.models.SellerOfRecord;
import java.io.IOException;

QueryPaymentMethodRegistrationRequest queryPaymentMethodRegistrationRequest = new QueryPaymentMethodRegistrationRequest.Builder(
    "country4",
    "merchant-id2",
    "payment-method2",
    new SellerOfRecord.Builder(
        "73tdolramou0m6jnqyb6pkk3"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.networkId("network-id8")
.paymentMethodRegistrationId("payment-method-registration-id2")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

