
# Account Profile

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of
our payment product. Please disregard unless otherwise directed to include in your integration.**

Returned if result.status == OK and the include-account-profile flag in the request is not explicitly set to false.

*This model accepts additional fields of type Object.*

## Structure

`AccountProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CarrierData` | [`List<AccountProfileAttribute>`](../../doc/models/account-profile-attribute.md) | Optional | - | List<AccountProfileAttribute> getCarrierData() | setCarrierData(List<AccountProfileAttribute> carrierData) |
| `LocalData` | [`List<AccountProfileAttribute>`](../../doc/models/account-profile-attribute.md) | Optional | - | List<AccountProfileAttribute> getLocalData() | setLocalData(List<AccountProfileAttribute> localData) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.AccountProfile;
import com.boku.gbapi4stage.models.AccountProfileAttribute;
import java.io.IOException;
import java.util.Arrays;

AccountProfile accountProfile = new AccountProfile.Builder()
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
    .build();
```

