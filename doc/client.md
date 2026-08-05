
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| country | `String` | Country code in ISO 3166-1-alpha-2 standard<br>*Default*: `"gb"` |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.MERCHANT_TEST_ENVIRONMENT`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](../doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |

The API client can be initialized as follows:

```java
import com.boku.gbapi4stage.BokuDirectPaymentsApiClient;
import com.boku.gbapi4stage.Environment;
import com.boku.gbapi4stage.exceptions.ApiException;
import com.boku.gbapi4stage.http.response.ApiResponse;
import javax.xml.bind.JAXBException;
import org.slf4j.event.Level;

public class Program {
    public static void main(String[] args) {
        BokuDirectPaymentsApiClient client = new BokuDirectPaymentsApiClient.Builder()
            .loggingConfig(builder -> builder
                    .level(Level.DEBUG)
                    .requestConfig(logConfigBuilder -> logConfigBuilder.body(true))
                    .responseConfig(logConfigBuilder -> logConfigBuilder.headers(true)))
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .environment(Environment.MERCHANT_TEST_ENVIRONMENT)
            .country("gb")
            .build();

    }
}
```

## Boku Direct Payments APIClient Class

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

### Apis

| Name | Description | Return Type |
|  --- | --- | --- |
| `getConsumerRegistrationApi()` | Provides access to ConsumerRegistration controller. | `ConsumerRegistrationApi` |
| `getChargeApi()` | Provides access to Charge controller. | `ChargeApi` |
| `getRefundApi()` | Provides access to Refund controller. | `RefundApi` |
| `getAccountResourcesApi()` | Provides access to AccountResources controller. | `AccountResourcesApi` |
| `getForexApi()` | Provides access to Forex controller. | `ForexApi` |
| `getFundCheckApi()` | Provides access to FundCheck controller. | `FundCheckApi` |
| `getConfigResourcesApi()` | Provides access to ConfigResources controller. | `ConfigResourcesApi` |
| `getSellerOfRecordApi()` | Provides access to SellerOfRecord controller. | `SellerOfRecordApi` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getCountry()` | Country code in ISO 3166-1-alpha-2 standard | `String` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getLoggingConfig()` | Logging Configuration instance. | [`ReadonlyLoggingConfiguration`](../doc/api-logging-configuration.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

