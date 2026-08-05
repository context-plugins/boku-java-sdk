
# Optin Terms

Content defining the specific terms and conditions associated with this opt-in. This may include pricing details or user consent requirements presented to the end user during the opt-in flow.

*This model accepts additional fields of type Object.*

## Structure

`OptinTerms`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OptinPurpose` | [`OptinPurpose`](../../doc/models/optin-purpose.md) | Required | Purpose of the Opt-In<br>Defines the behavioral scope and validity of an opt-in. The value determines how long the user’s authorization remains valid and under what conditions it may be reused.<br><br>Supported Values:<br><br>- standing-approval: Default opt-in behavior. Valid for subsequent charges until explicitly revoked by the user.<br>- single-transaction: Valid for a single charge only. Any attempt to reuse this opt-in will result in an error.<br>- subscription: Valid for recurring charges as part of a single subscription. Remains valid until revoked.<br>- standing-approval-mandate: Valid for transaction behaviors defined by the user for a specific processing bank and merchant. Must be used in conjunction with mandate-constraints.<br>- subscription-mandate: Valid for subsequent charges until revoked. It indicates that the mandate will be used for recurring charges as part of a single subscription. Must be used with Mandate Constraints and requires a Product SKU, which must match between opt-in and charge. | OptinPurpose getOptinPurpose() | setOptinPurpose(OptinPurpose optinPurpose) |
| `Amount` | `Double` | Optional | Total charge amount, inclusive of tax.<br><br>- If provided and `optin-purpose` is set to `single-transaction`, the subsequent charge must match this exact amount.<br><br>- If omitted or if `optin-purpose` is not `single-transaction`, any valid amount may be used in the subsequent charge.<br><br>**Constraints**: `>= 0.001` | Double getAmount() | setAmount(Double amount) |
| `Currency` | `String` | Optional | Three-letter currency code as defined by ISO 4217.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` | String getCurrency() | setCurrency(String currency) |
| `MandateConstraints` | [`List<MandateConstraint>`](../../doc/models/mandate-constraint.md) | Optional | Defines transaction behavior constraints associated with a mandate. This field is used to specify conditions under which transactions may be processed.<br><br>Applicable only when `optin-purpose` is set to `standing-approval-mandate` or `subscription-mandate`and `optin-type` is set to `hosted`. | List<MandateConstraint> getMandateConstraints() | setMandateConstraints(List<MandateConstraint> mandateConstraints) |
| `ProductSku` | `String` | Optional | A merchant-defined identifier for the subscription product. Required only when the optin purpose is 'subscription-mandate'. The SKU used in the charge request must match the one provided during optin.<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `24` | String getProductSku() | setProductSku(String productSku) |
| `ValidThrough` | `LocalDateTime` | Optional | Time this opt-in will be valid until in UTC time zone (`"YYYY-MM-DD hh:mm:ss"`) for `"single-transaction"`, `"subscription"`, and `"subscription-mandate"` opt-in purposes.<br><br>**Single Transaction**<br><br>- If present, opt-in will be valid between time of request and specified time.<br><br>- If absent, opt-in will be valid between time of request and time of request + 24 hours.<br><br>**Subscription**<br><br>- If present, opt-in will be valid until specified time. _While optional, this field is required for some payment methods_.<br><br>**Subscription-Mandate**<br><br>- If present, opt-in will be valid until specified time.<br><br>- NOTE:  Enforcement of mandate expiry is the responsibility of the issuer. Boku does not proactively cancel the opt-in or block charges after this date, but any charge attempted post-expiry will typically be declined by the issuer and surfaced as a failed transaction.<br><br>This element is not applicable to `"standing-approval"` opt-in purpose. | LocalDateTime getValidThrough() | setValidThrough(LocalDateTime validThrough) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.DateTimeHelper;
import com.boku.gbapi4stage.models.MandateConstraint;
import com.boku.gbapi4stage.models.MandatePeriod;
import com.boku.gbapi4stage.models.OptinPurpose;
import com.boku.gbapi4stage.models.OptinTerms;
import java.io.IOException;
import java.util.Arrays;

OptinTerms optinTerms = new OptinTerms.Builder(
    OptinPurpose.SINGLETRANSACTION
)
.amount(12.34D)
.currency("GBP")
.mandateConstraints(Arrays.asList(
        new MandateConstraint.Builder(
            MandatePeriod.MONTH,
            182.46D
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ))
.productSku("product-sku2")
.validThrough(DateTimeHelper.fromRfc8601DateTime("2020-09-18T16:00:00"))
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

