
# Optin Request

'optin' Request - General Parameters

*This model accepts additional fields of type Object.*

## Structure

`OptinRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Country` | `String` | Required | Two-letter country code in ISO 3166-1 alpha-2 format (e.g., `US`, `GB`, `DE`).<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `MerchantConsumerId` | `String` | Required | Unique identifier for the consumer, assigned by the merchant.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `64` | String getMerchantConsumerId() | setMerchantConsumerId(String merchantConsumerId) |
| `MerchantId` | `String` | Required | Boku assigned Merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant assigned unique request ID. Multiple requests received with the same `requestId` will be handled idempotently within the configured idempotency window.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `OptinType` | [`OptinType`](../../doc/models/optin-type.md) | Required | Specifies which method to use to perform the opt-in. | OptinType getOptinType() | setOptinType(OptinType optinType) |
| `AcceptNetworks` | [`OptinAcceptNetworks`](../../doc/models/optin-accept-networks.md) | Optional | A container element that allows the merchant to restrict which networks are permitted for this request.<br><br>- If omitted, all networks enabled on the merchant account will be allowed.<br><br>- If specified, only the networks listed and enabled for the merchant will be permitted. | OptinAcceptNetworks getAcceptNetworks() | setAcceptNetworks(OptinAcceptNetworks acceptNetworks) |
| `ConsumerIpAddress` | `String` | Optional | IP address of the end user at the time of opt-in. Used to support fraud detection through internal risk assessments and partner-specific decisioning. Supports both IPv4 and IPv6 formats.<br><br>**Constraints**: *Minimum Length*: `7`, *Maximum Length*: `39` | String getConsumerIpAddress() | setConsumerIpAddress(String consumerIpAddress) |
| `ConsumerTransactionData` | `Map<String, String>` | Optional | - | Map<String, String> getConsumerTransactionData() | setConsumerTransactionData(Map<String, String> consumerTransactionData) |
| `Hosted` | [`OptinRequestHosted`](../../doc/models/optin-request-hosted.md) | Optional | Container for parameters required _**only**_ when `optin-type` is `hosted`. | OptinRequestHosted getHosted() | setHosted(OptinRequestHosted hosted) |
| `MerchantOptinId` | `String` | Optional | Merchant assigned unique optin ID (only supported for hosted and otp optin types). _Optional. However, if provided, it must remain the same for idempotent requests._<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantOptinId() | setMerchantOptinId(String merchantOptinId) |
| `Msisdn` | `String` | Optional | Consumer’s mobile phone number.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `25` | String getMsisdn() | setMsisdn(String msisdn) |
| `NotificationUrl` | `String` | Optional | URL to which Boku will send a notification once the opt-in is ready for the `validate-optin` call.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getNotificationUrl() | setNotificationUrl(String notificationUrl) |
| `OptinDescription` | `String` | Optional | Describes the optin or product type associated with the request—for example, a free trial, subscription, or other merchant-defined context.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getOptinDescription() | setOptinDescription(String optinDescription) |
| `PaymentMethod` | `String` | Optional | The payment method selected by the consumer. Each wallet provider is represented as a distinct payment method. A full list of supported values is available upon request from your Boku integration team.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getPaymentMethod() | setPaymentMethod(String paymentMethod) |
| `SellerOfRecord` | [`SellerOfRecord`](../../doc/models/seller-of-record.md) | Optional | Optin and Charge Request API can be made for specific Seller of Record previously registered with Boku. | SellerOfRecord getSellerOfRecord() | setSellerOfRecord(SellerOfRecord sellerOfRecord) |
| `ServiceName` | `String` | Optional | Merchant assigned service name to display in the optin and verify device SMS messages. This field is only applicable when `optin-type` is `otp`.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `30` | String getServiceName() | setServiceName(String serviceName) |
| `SourceCountry` | `String` | Optional | Country where the operation is initiated (e.g., the storefront location), specified using the ISO 3166-1 alpha-2 country code format.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getSourceCountry() | setSourceCountry(String sourceCountry) |
| `Terms` | [`OptinTerms`](../../doc/models/optin-terms.md) | Optional | Content defining the specific terms and conditions associated with this opt-in. This may include pricing details or user consent requirements presented to the end user during the opt-in flow. | OptinTerms getTerms() | setTerms(OptinTerms terms) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.DateTimeHelper;
import com.boku.gbapi4stage.models.OptinAcceptNetworks;
import com.boku.gbapi4stage.models.OptinNetwork;
import com.boku.gbapi4stage.models.OptinPurpose;
import com.boku.gbapi4stage.models.OptinRequest;
import com.boku.gbapi4stage.models.OptinRequestHosted;
import com.boku.gbapi4stage.models.OptinTerms;
import com.boku.gbapi4stage.models.OptinType;
import com.boku.gbapi4stage.models.SellerOfRecord;
import java.io.IOException;
import java.util.Arrays;
import java.util.LinkedHashMap;

OptinRequest optinRequest = new OptinRequest.Builder(
    "country4",
    "merchant-consumer-id4",
    "merchant-id8",
    "merchant-request-id2",
    OptinType.HOSTED
)
.acceptNetworks(new OptinAcceptNetworks.Builder(
        Arrays.asList(
            new OptinNetwork.Builder()
                .id("id8")
                .mcc("mcc8")
                .mnc("mnc0")
                .name("name8")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
        )
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.consumerIpAddress("consumer-ip-address8")
.consumerTransactionData(new LinkedHashMap<String, String>() {{
        put("key0", "consumer-transaction-data1");
        put("key1", "consumer-transaction-data2");
        put("key2", "consumer-transaction-data3");
    }})
.hosted(new OptinRequestHosted.Builder(
        "https://merchant.com/redirect/2032405"
    )
    .qrInfo(null)
    .useMobileFlow(false)
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.merchantOptinId("merchant-optin-id6")
.sellerOfRecord(new SellerOfRecord.Builder(
        "73tdolramou0m6jnqyb6pkk3"
    )
    .build())
.terms(new OptinTerms.Builder(
        OptinPurpose.SINGLETRANSACTION
    )
    .amount(12.34D)
    .currency("GBP")
    .validThrough(DateTimeHelper.fromRfc8601DateTime("2020-09-18T16:00:00"))
    .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

