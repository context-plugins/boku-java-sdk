
# Begin Single Charge Request

'begin-single-charge' Request - General Parameters

*This model accepts additional fields of type Object.*

## Structure

`BeginSingleChargeRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ChargeType` | [`ChargeType`](../../doc/models/charge-type.md) | Required | Type of charge. | ChargeType getChargeType() | setChargeType(ChargeType chargeType) |
| `Country` | `String` | Required | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `Currency` | `String` | Required | ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` | String getCurrency() | setCurrency(String currency) |
| `Hosted` | [`BeginSingleChargeRequestHosted`](../../doc/models/begin-single-charge-request-hosted.md) | Required | - | BeginSingleChargeRequestHosted getHosted() | setHosted(BeginSingleChargeRequestHosted hosted) |
| `MerchantConsumerId` | `String` | Required | Unique identifier for the consumer, assigned by the merchant.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `64` | String getMerchantConsumerId() | setMerchantConsumerId(String merchantConsumerId) |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantItemDescription` | `String` | Required | A description of the purchased item.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantItemDescription() | setMerchantItemDescription(String merchantItemDescription) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>Multiple requests received with the same merchant-request-id will be handled idempotently within the idempotency window.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `MerchantTransactionId` | `String` | Required | Merchant-assigned transaction ID.<br><br>_***Boku recommends merchants send this ID for future reference.**_<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantTransactionId() | setMerchantTransactionId(String merchantTransactionId) |
| `PaymentMethod` | `String` | Required | The payment method selected by the consumer.<br><br>Each wallet provider will be its own payment method. A list of available values will be provided on demand.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getPaymentMethod() | setPaymentMethod(String paymentMethod) |
| `TotalAmount` | `double` | Required | Total amount to charge, including tax.<br><br>**Constraints**: `>= 0.001` | double getTotalAmount() | setTotalAmount(double totalAmount) |
| `ConsumerIpAddress` | `String` | Optional | The IP address of the consumer. Helps improve fraud detection by supporting internal risk checks and partner decisions. Supports IPv4 and IPv6 formats.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `39` | String getConsumerIpAddress() | setConsumerIpAddress(String consumerIpAddress) |
| `ConsumerTransactionData` | `Map<String, String>` | Optional | - | Map<String, String> getConsumerTransactionData() | setConsumerTransactionData(Map<String, String> consumerTransactionData) |
| `MerchantData` | `String` | Optional | Merchant-supplied metadata. This metadata is returned in the 'begin-single-charge' response and can be available in merchant reports.<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `255` | String getMerchantData() | setMerchantData(String merchantData) |
| `NotificationUrl` | `String` | Optional | Supplies the URL for Boku to send a notification once the charge is complete.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getNotificationUrl() | setNotificationUrl(String notificationUrl) |
| `SellerOfRecord` | [`SellerOfRecord`](../../doc/models/seller-of-record.md) | Optional | Optin and Charge Request API can be made for specific Seller of Record previously registered with Boku. | SellerOfRecord getSellerOfRecord() | setSellerOfRecord(SellerOfRecord sellerOfRecord) |
| `Settlement` | [`Settlement`](../../doc/models/settlement.md) | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Element containing settlement information about the original charge. | Settlement getSettlement() | setSettlement(Settlement settlement) |
| `SourceCountry` | `String` | Optional | ISO 3166-1 alpha-2 country code where this operation is occurring (e.g., which storefront).<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getSourceCountry() | setSourceCountry(String sourceCountry) |
| `Timeout` | [`Timeout`](../../doc/models/timeout.md) | Optional | Specifies how long to block waiting for a response | Timeout getTimeout() | setTimeout(Timeout timeout) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.BeginSingleChargeRequest;
import com.boku.gbapi4stage.models.BeginSingleChargeRequestHosted;
import com.boku.gbapi4stage.models.BeginSingleChargeRequestQrInfo;
import com.boku.gbapi4stage.models.ChargeType;
import com.boku.gbapi4stage.models.SellerOfRecord;
import com.boku.gbapi4stage.models.Timeout;
import com.boku.gbapi4stage.models.Type;
import java.io.IOException;
import java.util.LinkedHashMap;

BeginSingleChargeRequest beginSingleChargeRequest = new BeginSingleChargeRequest.Builder(
    ChargeType.HOSTED,
    "country0",
    "currency6",
    new BeginSingleChargeRequestHosted.Builder(
        "https://www.boku.com/forward"
    )
    .qrInfo(new BeginSingleChargeRequestQrInfo.Builder(
            Type.QRCONTENT
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
    .useMobileFlow(false)
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    "merchant-consumer-id0",
    "merchant-id6",
    "merchant-item-description0",
    "merchant-request-id8",
    "merchant-transaction-id0",
    "payment-method6",
    198.38D
)
.consumerIpAddress("consumer-ip-address4")
.consumerTransactionData(new LinkedHashMap<String, String>() {{
        put("key0", "consumer-transaction-data7");
    }})
.merchantData("merchant-data0")
.notificationUrl("notification-url2")
.sellerOfRecord(new SellerOfRecord.Builder(
        "73tdolramou0m6jnqyb6pkk3"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.timeout(new Timeout.Builder(
        10000L
    )
    .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

