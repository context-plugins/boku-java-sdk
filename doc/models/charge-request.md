
# Charge Request

'charge' Request - General Parameters

*This model accepts additional fields of type Object.*

## Structure

`ChargeRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Currency` | `String` | Required | ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` | String getCurrency() | setCurrency(String currency) |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantItemDescription` | `String` | Required | A short purchase description that appears on the consumer bill. A string longer than 20 characters will be truncated.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantItemDescription() | setMerchantItemDescription(String merchantItemDescription) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>Multiple requests received with the same merchant-request-id will be handled idempotently within the idempotency window.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `MerchantTransactionId` | `String` | Required | Merchant-assigned transaction ID.<br><br>_***Boku recommends merchants send this ID for future reference**_<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantTransactionId() | setMerchantTransactionId(String merchantTransactionId) |
| `TotalAmount` | `double` | Required | Total amount to charge, including tax.<br><br>**Constraints**: `>= 0.001` | double getTotalAmount() | setTotalAmount(double totalAmount) |
| `ConsumerIpAddress` | `String` | Optional | The IP address of the consumer. Helps improve fraud detection by supporting internal risk checks and partner decisions. Supports IPv4 and IPv6 formats.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `39` | String getConsumerIpAddress() | setConsumerIpAddress(String consumerIpAddress) |
| `MerchantData` | `String` | Optional | Merchant-supplied metadata. This metadata is returned in the 'charge' response and can be available in merchant reports.<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `255` | String getMerchantData() | setMerchantData(String merchantData) |
| `MerchantOptinId` | `String` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantOptinId() | setMerchantOptinId(String merchantOptinId) |
| `NotificationUrl` | `String` | Optional | Supplies the URL for Boku to send a notification once the charge is complete.<br><br>_***Required only for transactions open longer than 24 hours, such as direct debits. Consult your Integration Manager to confirm if this is needed for your integration.**_<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getNotificationUrl() | setNotificationUrl(String notificationUrl) |
| `OptinId` | `String` | Optional | Boku-assigned consumer opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getOptinId() | setOptinId(String optinId) |
| `ProductSku` | `String` | Optional | A merchant-defined identifier for the subscription product. Required only when the opt-in purpose is 'subscription-mandate'. The SKU used in the charge request must match the one provided during opt-in. | String getProductSku() | setProductSku(String productSku) |
| `SellerOfRecord` | [`SellerOfRecord`](../../doc/models/seller-of-record.md) | Optional | Optin and Charge Request API can be made for specific Seller of Record previously registered with Boku. | SellerOfRecord getSellerOfRecord() | setSellerOfRecord(SellerOfRecord sellerOfRecord) |
| `Settlement` | [`Settlement`](../../doc/models/settlement.md) | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Element containing settlement information about the original charge. | Settlement getSettlement() | setSettlement(Settlement settlement) |
| `SourceCountry` | `String` | Optional | ISO 3166-1 alpha-2 country code where this operation is occurring (e.g., which storefront).<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getSourceCountry() | setSourceCountry(String sourceCountry) |
| `Subscription` | [`Subscription`](../../doc/models/subscription.md) | Optional | - | Subscription getSubscription() | setSubscription(Subscription subscription) |
| `Timeout` | [`Timeout`](../../doc/models/timeout.md) | Optional | Specifies how long to block waiting for a response | Timeout getTimeout() | setTimeout(Timeout timeout) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.ChargeRequest;
import com.boku.gbapi4stage.models.Timeout;
import java.io.IOException;

ChargeRequest chargeRequest = new ChargeRequest.Builder(
    "GBP",
    "gatewaymerchant",
    "Puzzle game",
    "1002008",
    "9002005",
    12.34D
)
.consumerIpAddress("24.196.237.108")
.merchantData("TY235g897qWs")
.merchantOptinId("merchant-optin-id4")
.notificationUrl("notification-url4")
.optinId("IVXecDoa2f6Y3oOqp1f7")
.timeout(new Timeout.Builder(
        10000L
    )
    .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

