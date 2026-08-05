
# Charge plus Optin Request

'charge-plus-optin' Request - General Parameters

*This model accepts additional fields of type Object.*

## Structure

`ChargePlusOptinRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ChargeType` | [`ChargeType1`](../../doc/models/charge-type-1.md) | Required | Type of charge | ChargeType1 getChargeType() | setChargeType(ChargeType1 chargeType) |
| `Country` | `String` | Required | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `Currency` | `String` | Required | ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` | String getCurrency() | setCurrency(String currency) |
| `Hosted` | [`ChargePlusOptinRequestHosted`](../../doc/models/charge-plus-optin-request-hosted.md) | Required | - | ChargePlusOptinRequestHosted getHosted() | setHosted(ChargePlusOptinRequestHosted hosted) |
| `MerchantConsumerId` | `String` | Required | Unique identifier for the consumer, assigned by the merchant.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `64` | String getMerchantConsumerId() | setMerchantConsumerId(String merchantConsumerId) |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantItemDescription` | `String` | Required | A description of the purchased item.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantItemDescription() | setMerchantItemDescription(String merchantItemDescription) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>Multiple requests received with the same merchant-request-id will be handled idempotently within the idempotency window.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `MerchantTransactionId` | `String` | Required | Merchant-assigned transaction ID.<br><br>_***Boku recommends merchants send this ID for future reference.**_<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantTransactionId() | setMerchantTransactionId(String merchantTransactionId) |
| `NotificationUrl` | `String` | Required | Supplies the URL for Boku to send a notification once the charge is complete.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getNotificationUrl() | setNotificationUrl(String notificationUrl) |
| `PaymentMethod` | `String` | Required | The payment method selected by the consumer.<br><br>Each wallet provider will be its own payment method. A list of available values will be provided on demand.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getPaymentMethod() | setPaymentMethod(String paymentMethod) |
| `TotalAmount` | `double` | Required | Total amount to charge, including tax.<br><br>**Constraints**: `>= 0.001` | double getTotalAmount() | setTotalAmount(double totalAmount) |
| `BankId` | `String` | Optional | The Boku Bank ID selected by the consumer.<br><br>_***Note: This field is required only for specific payment issuers. Please contact your Integration Manager to confirm whether it's needed for your integration.**_<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getBankId() | setBankId(String bankId) |
| `ConsumerIpAddress` | `String` | Optional | The IP address of the consumer. Helps improve fraud detection by supporting internal risk checks and partner decisions. Supports IPv4 and IPv6 formats.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `39` | String getConsumerIpAddress() | setConsumerIpAddress(String consumerIpAddress) |
| `ConsumerTransactionData` | `Map<String, String>` | Optional | - | Map<String, String> getConsumerTransactionData() | setConsumerTransactionData(Map<String, String> consumerTransactionData) |
| `MerchantData` | `String` | Optional | Merchant-supplied metadata. This metadata is returned in the 'charge-plus-optin' response and can be available in merchant reports.<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `255` | String getMerchantData() | setMerchantData(String merchantData) |
| `MerchantOptinId` | `String` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantOptinId() | setMerchantOptinId(String merchantOptinId) |
| `OptinTerms` | [`OptinTerms`](../../doc/models/optin-terms.md) | Optional | Content defining the specific terms and conditions associated with this opt-in. This may include pricing details or user consent requirements presented to the end user during the opt-in flow. | OptinTerms getOptinTerms() | setOptinTerms(OptinTerms optinTerms) |
| `SellerOfRecord` | [`SellerOfRecord`](../../doc/models/seller-of-record.md) | Optional | Optin and Charge Request API can be made for specific Seller of Record previously registered with Boku. | SellerOfRecord getSellerOfRecord() | setSellerOfRecord(SellerOfRecord sellerOfRecord) |
| `SourceCountry` | `String` | Optional | - | String getSourceCountry() | setSourceCountry(String sourceCountry) |
| `Timeout` | [`Timeout`](../../doc/models/timeout.md) | Optional | Specifies how long to block waiting for a response | Timeout getTimeout() | setTimeout(Timeout timeout) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.DateTimeHelper;
import com.boku.gbapi4stage.models.ChargePlusOptinRequest;
import com.boku.gbapi4stage.models.ChargePlusOptinRequestHosted;
import com.boku.gbapi4stage.models.ChargeType1;
import com.boku.gbapi4stage.models.OptinPurpose;
import com.boku.gbapi4stage.models.OptinTerms;
import com.boku.gbapi4stage.models.SellerOfRecord;
import com.boku.gbapi4stage.models.Timeout;
import java.io.IOException;
import java.util.LinkedHashMap;

ChargePlusOptinRequest chargePlusOptinRequest = new ChargePlusOptinRequest.Builder(
    ChargeType1.HOSTED,
    "country4",
    "currency0",
    new ChargePlusOptinRequestHosted.Builder(
        "https://www.boku.com/forward"
    )
    .useMobileFlow(false)
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    "merchant-consumer-id4",
    "merchant-id2",
    "merchant-item-description4",
    "merchant-request-id8",
    "merchant-transaction-id4",
    "notification-url6",
    "payment-method2",
    133.78D
)
.bankId("bank-id0")
.consumerIpAddress("consumer-ip-address2")
.consumerTransactionData(new LinkedHashMap<String, String>() {{
        put("key0", "consumer-transaction-data1");
    }})
.merchantData("merchant-data4")
.merchantOptinId("merchant-optin-id4")
.optinTerms(new OptinTerms.Builder(
        OptinPurpose.SINGLETRANSACTION
    )
    .amount(12.34D)
    .currency("GBP")
    .validThrough(DateTimeHelper.fromRfc8601DateTime("2020-09-18T16:00:00"))
    .build())
.sellerOfRecord(new SellerOfRecord.Builder(
        "73tdolramou0m6jnqyb6pkk3"
    )
    .build())
.timeout(new Timeout.Builder(
        10000L
    )
    .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

