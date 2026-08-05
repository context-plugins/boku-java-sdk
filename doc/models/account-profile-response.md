
# Account Profile Response

'account-profile' Response - General Elements

*This model accepts additional fields of type Object.*

## Structure

`AccountProfileResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `Records` | [`List<AccountProfileResponseRecord>`](../../doc/models/account-profile-response-record.md) | Optional | Container element for a list of returned record elements. Provided if result status == OK. | List<AccountProfileResponseRecord> getRecords() | setRecords(List<AccountProfileResponseRecord> records) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.AccountProfile;
import com.boku.gbapi4stage.models.AccountProfileAttribute;
import com.boku.gbapi4stage.models.AccountProfileResponse;
import com.boku.gbapi4stage.models.AccountProfileResponseRecord;
import com.boku.gbapi4stage.models.AccountProfileResultStatus;
import com.boku.gbapi4stage.models.AccountProfileSelector;
import com.boku.gbapi4stage.models.InvalidRequestField;
import com.boku.gbapi4stage.models.OptinState;
import com.boku.gbapi4stage.models.OptinStatus;
import com.boku.gbapi4stage.models.Result;
import com.boku.gbapi4stage.models.ResultStatus;
import java.io.IOException;
import java.util.Arrays;

AccountProfileResponse accountProfileResponse = new AccountProfileResponse.Builder(
    new Result.Builder(
        "Operation Successful",
        0,
        false,
        ResultStatus.OK
    )
    .invalidRequestFields(Arrays.asList(
            new InvalidRequestField.Builder()
                .path("path0")
                .reason("reason2")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
        ))
    .retryDelay(68)
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.records(Arrays.asList(
        new AccountProfileResponseRecord.Builder(
            AccountProfileResultStatus.OK,
            new AccountProfileSelector.Builder()
                .acr("acr0")
                .merchantOptinId("merchant-optin-id8")
                .msisdn("msisdn2")
                .networkId("network-id4")
                .optinId("535763050955802561:US")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
        )
        .accountProfile(new AccountProfile.Builder()
                .carrierData(Arrays.asList(
                    new AccountProfileAttribute.Builder()
                        .key("account-type")
                        .value("value0")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("eligibility")
                        .value("value0")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("account-status")
                        .value("value0")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("spend-limit")
                        .value("value0")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("insufficient-funds")
                        .value("value0")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("prepaid-balance")
                        .value("value0")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("account-tenure")
                        .value("value0")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("spend-limit-amount")
                        .value("value0")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("spend-limit-type")
                        .value("value0")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("iccide")
                        .value("value0")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("purchase")
                        .value("value0")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("failed-transactions")
                        .value("value0")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("first-name")
                        .value("value0")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("autopay")
                        .value("value0")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build()
                ))
                .localData(Arrays.asList(
                    new AccountProfileAttribute.Builder()
                        .key("account-blacklisted")
                        .value("value8")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("integrator-account-tenure")
                        .value("value8")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("integrator-other-merchant-purchase")
                        .value("value8")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("successful-transaction-value")
                        .value("value8")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("successful-transaction-count")
                        .value("value8")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("successful-transaction")
                        .value("value8")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("refunded")
                        .value("value8")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("refund-value")
                        .value("value8")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("refund-count")
                        .value("value8")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build()
                ))
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build())
        .optinId("535763050955802561:US")
        .optinState(new OptinState.Builder(
                "GB",
                OptinStatus.ACTIVE
            )
            .accountIdentifier("account-identifier2")
            .issuerUniqueUserId("issuer-unique-user-id4")
            .msisdn("12015555964")
            .msisdnTail("5964")
            .networkId("13f050")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build())
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build(),
        new AccountProfileResponseRecord.Builder(
            AccountProfileResultStatus.OK,
            new AccountProfileSelector.Builder()
                .acr("acr0")
                .merchantOptinId("merchant-optin-id8")
                .msisdn("msisdn2")
                .networkId("network-id4")
                .optinId("535763059545737153:US")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
        )
        .accountProfile(new AccountProfile.Builder()
                .carrierData(Arrays.asList(
                    new AccountProfileAttribute.Builder()
                        .key("account-status")
                        .value("value0")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build()
                ))
                .localData(Arrays.asList(
                    new AccountProfileAttribute.Builder()
                        .key("blacklisted")
                        .value("value8")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("refunded")
                        .value("value8")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("successful-transaction")
                        .value("value8")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                    new AccountProfileAttribute.Builder()
                        .key("tenure")
                        .value("value8")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build()
                ))
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build())
        .optinId("535763059545737153:US")
        .optinState(new OptinState.Builder(
                "GB",
                OptinStatus.ACTIVE
            )
            .accountIdentifier("account-identifier2")
            .issuerUniqueUserId("issuer-unique-user-id4")
            .msisdn("12015555964")
            .msisdnTail("5964")
            .networkId("13f050")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build())
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ))
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

