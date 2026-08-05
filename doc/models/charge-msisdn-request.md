
# Charge Msisdn Request

*This model accepts additional fields of type Object.*

## Structure

`ChargeMsisdnRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Country` | `String` | Required | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `Currency` | `String` | Required | ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` | String getCurrency() | setCurrency(String currency) |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantItemDescription` | `String` | Required | A short purchase description that appears on the consumer bill. A string longer than 20 characters will be truncated.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantItemDescription() | setMerchantItemDescription(String merchantItemDescription) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `MerchantTransactionId` | `String` | Required | Merchant-assigned transaction ID.<br><br>_***Boku recommends merchants send this ID for future reference**_<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantTransactionId() | setMerchantTransactionId(String merchantTransactionId) |
| `Msisdn` | `String` | Required | Consumer's mobile phone number.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `25` | String getMsisdn() | setMsisdn(String msisdn) |
| `Network` | `String` | Required | Alphanumeric code for the Carrier's Network ID. Any alphabetical characters must be in lower case (i.e. a-z)<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `10` | String getNetwork() | setNetwork(String network) |
| `TotalAmount` | `double` | Required | Total amount to charge, including tax.<br><br>**Constraints**: `>= 0.001` | double getTotalAmount() | setTotalAmount(double totalAmount) |
| `MerchantData` | `String` | Optional | Merchant-supplied metadata. This metadata is returned in the 'charge' response and can be available in merchant reports.<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `255` | String getMerchantData() | setMerchantData(String merchantData) |
| `NotificationUrl` | `String` | Optional | - | String getNotificationUrl() | setNotificationUrl(String notificationUrl) |
| `Timeout` | [`Timeout`](../../doc/models/timeout.md) | Optional | Specifies how long to block waiting for a response | Timeout getTimeout() | setTimeout(Timeout timeout) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.ChargeMsisdnRequest;
import com.boku.gbapi4stage.models.Timeout;
import java.io.IOException;

ChargeMsisdnRequest chargeMsisdnRequest = new ChargeMsisdnRequest.Builder(
    "country2",
    "currency8",
    "merchant-id6",
    "merchant-item-description2",
    "merchant-request-id0",
    "merchant-transaction-id2",
    "msisdn8",
    "network4",
    157.4D
)
.merchantData("merchant-data2")
.notificationUrl("notification-url4")
.timeout(new Timeout.Builder(
        10000L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

