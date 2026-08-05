
# Settlement

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

Element containing settlement information about the original charge.

*This model accepts additional fields of type Object.*

## Structure

`Settlement`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountId` | `String` | Optional | Merchant-supplied identifier used to route funds to the appropriate settlement bank account for the transaction. | String getAccountId() | setAccountId(String accountId) |
| `Currency` | `String` | Optional | ISO 4217 three-letter settlement currency code. | String getCurrency() | setCurrency(String currency) |
| `ExchangeRate` | `Double` | Optional | The exchange rate used to calculate the gross merchant amount.<br>Calculation:<br>gross-merchant-amount = local-currency-charge-amount × exchange-rate<br><br>Maximum of 10 decimal places is supported.  If a value with more than 10 decimal places is provided, the request will fail validation and an encoding error will be returned. | Double getExchangeRate() | setExchangeRate(Double exchangeRate) |
| `GrossMerchantAmount` | `Double` | Optional | Gross transaction amount converted to desired settlement currency<br><br>**Constraints**: `>= 0.001` | Double getGrossMerchantAmount() | setGrossMerchantAmount(Double grossMerchantAmount) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.boku.gbapi4stage.ApiHelper;
import com.boku.gbapi4stage.models.Settlement;
import java.io.IOException;

Settlement settlement = new Settlement.Builder()
    .accountId("account-id2")
    .currency("currency2")
    .exchangeRate(221.16D)
    .grossMerchantAmount(26.12D)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

