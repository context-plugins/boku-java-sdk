
# Optin State

Gives the state of the opt-in at the time this response was returned

*This model accepts additional fields of type Object.*

## Structure

`OptinState`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Country` | `String` | Required | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `OptinStatus` | [`OptinStatus`](../../doc/models/optin-status.md) | Required | Gives the status of the opt-in at the time this response was returned | OptinStatus getOptinStatus() | setOptinStatus(OptinStatus optinStatus) |
| `AccountIdentifier` | `String` | Optional | Free-text consumer account identifier provided by the payment provider. This value will be recognizable to the user and might not be unique.<br><br>**Constraints**: *Maximum Length*: `100` | String getAccountIdentifier() | setAccountIdentifier(String accountIdentifier) |
| `IssuerUniqueUserId` | `String` | Optional | Unique user ID provided by the payment provider. This value could be an ID that is not recognizable to the user.<br><br>**Constraints**: *Maximum Length*: `255` | String getIssuerUniqueUserId() | setIssuerUniqueUserId(String issuerUniqueUserId) |
| `Msisdn` | `String` | Optional | Consumer's mobile phone number. | String getMsisdn() | setMsisdn(String msisdn) |
| `MsisdnTail` | `String` | Optional | Trailing digits of the consumer's mobile phone number. Useful if carrier does not allow storage of full MSISDN | String getMsisdnTail() | setMsisdnTail(String msisdnTail) |
| `NetworkId` | `String` | Optional | The internal network ID of the user, as declared in `network-info` -> `network[id]`<br><br>**Constraints**: *Maximum Length*: `10` | String getNetworkId() | setNetworkId(String networkId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.OptinState;
import com.boku.gbapi4stage.models.OptinStatus;
import java.io.IOException;

OptinState optinState = new OptinState.Builder(
    "GB",
    OptinStatus.PENDINGVALIDATE
)
.accountIdentifier("te****st@boku.com")
.issuerUniqueUserId("cc1c4f3")
.msisdn("msisdn2")
.msisdnTail("msisdn-tail0")
.networkId("gb-super")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

