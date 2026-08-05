
# Account Profile Response Record

Container element for a list of returned record elements. Provided if result status == OK.

*This model accepts additional fields of type Object.*

## Structure

`AccountProfileResponseRecord`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Result` | [`AccountProfileResultStatus`](../../doc/models/account-profile-result-status.md) | Required | The status of the operation | AccountProfileResultStatus getResult() | setResult(AccountProfileResultStatus result) |
| `Selector` | [`AccountProfileSelector`](../../doc/models/account-profile-selector.md) | Required | Account Profile Selector - General elements | AccountProfileSelector getSelector() | setSelector(AccountProfileSelector selector) |
| `AccountProfile` | [`AccountProfile`](../../doc/models/account-profile.md) | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of<br>our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Returned if result.status == OK and the include-account-profile flag in the request is not explicitly set to false. | AccountProfile getAccountProfile() | setAccountProfile(AccountProfile accountProfile) |
| `OptinId` | `String` | Optional | - | String getOptinId() | setOptinId(String optinId) |
| `OptinState` | [`OptinState`](../../doc/models/optin-state.md) | Optional | Gives the state of the opt-in at the time this response was returned | OptinState getOptinState() | setOptinState(OptinState optinState) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.AccountProfile;
import com.boku.gbapi4stage.models.AccountProfileAttribute;
import com.boku.gbapi4stage.models.AccountProfileResponseRecord;
import com.boku.gbapi4stage.models.AccountProfileResultStatus;
import com.boku.gbapi4stage.models.AccountProfileSelector;
import com.boku.gbapi4stage.models.OptinState;
import com.boku.gbapi4stage.models.OptinStatus;
import java.io.IOException;
import java.util.Arrays;

AccountProfileResponseRecord accountProfileResponseRecord = new AccountProfileResponseRecord.Builder(
    AccountProfileResultStatus.OK,
    new AccountProfileSelector.Builder()
        .acr("")
        .merchantOptinId("merchant-optin-id8")
        .msisdn("15555551212")
        .networkId("my-network")
        .optinId("FAHVkwAAABNDTgAAAAAAAA")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
)
.accountProfile(new AccountProfile.Builder()
        .carrierData(Arrays.asList(
            new AccountProfileAttribute.Builder()
                .key("email")
                .value("value0")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build(),
            new AccountProfileAttribute.Builder()
                .key("imsi")
                .value("value0")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build(),
            new AccountProfileAttribute.Builder()
                .key("eligibility")
                .value("value0")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build(),
            new AccountProfileAttribute.Builder()
                .key("account-type")
                .value("value0")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
        ))
        .localData(Arrays.asList(
            new AccountProfileAttribute.Builder()
                .key("key1")
                .value("value8")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
        ))
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
.optinId("optin-id6")
.optinState(new OptinState.Builder(
        "GB",
        OptinStatus.PENDINGVALIDATE
    )
    .accountIdentifier("te****st@boku.com")
    .issuerUniqueUserId("cc1c4f3")
    .msisdn("msisdn8")
    .msisdnTail("msisdn-tail4")
    .networkId("gb-super")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

