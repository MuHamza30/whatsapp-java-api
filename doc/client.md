
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| version | `String` | *Default*: `"DefaultParameterValue"` |
| environment | `Environment` | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| bearerAuthCredentials | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

```java
import com.facebook.graph.Environment;
import com.facebook.graph.WhatsAppCloudAPIClient;
import com.facebook.graph.authentication.BearerAuthModel;
import com.facebook.graph.exceptions.ApiException;
import java.io.IOException;

public class Program {
    public static void main(String[] args) {
        WhatsAppCloudAPIClient client = new WhatsAppCloudAPIClient.Builder()
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .bearerAuthCredentials(new BearerAuthModel.Builder(
                    "AccessToken"
                )
                .build())
            .environment(Environment.PRODUCTION)
            .version("DefaultParameterValue")
            .build();

    }
}
```

## WhatsApp Cloud APIClient Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description | Return Type |
|  --- | --- | --- |
| `getGetStartedController()` | Provides access to GetStarted controller. | `GetStartedController` |
| `getWhatsAppBusinessAccountsWABAsController()` | Provides access to WhatsAppBusinessAccountsWABAs controller. | `WhatsAppBusinessAccountsWABAsController` |
| `getRegistrationController()` | Provides access to Registration controller. | `RegistrationController` |
| `getPhoneNumbersController()` | Provides access to PhoneNumbers controller. | `PhoneNumbersController` |
| `getWebhookPayloadReferenceController()` | Provides access to WebhookPayloadReference controller. | `WebhookPayloadReferenceController` |
| `getWebhookSubscriptionsController()` | Provides access to WebhookSubscriptions controller. | `WebhookSubscriptionsController` |
| `getMessagesController()` | Provides access to Messages controller. | `MessagesController` |
| `getTemplatesController()` | Provides access to Templates controller. | `TemplatesController` |
| `getCreateFlowController()` | Provides access to CreateFlow controller. | `CreateFlowController` |
| `getUpdateFlowController()` | Provides access to UpdateFlow controller. | `UpdateFlowController` |
| `getSetupEndpointEncryptionController()` | Provides access to SetupEndpointEncryption controller. | `SetupEndpointEncryptionController` |
| `getSendFlowController()` | Provides access to SendFlow controller. | `SendFlowController` |
| `getGetEndpointMetricsController()` | Provides access to GetEndpointMetrics controller. | `GetEndpointMetricsController` |
| `getMediaController()` | Provides access to Media controller. | `MediaController` |
| `getTypingindicatorsController()` | Provides access to Typingindicators controller. | `TypingindicatorsController` |
| `getBusinessProfilesController()` | Provides access to BusinessProfiles controller. | `BusinessProfilesController` |
| `getCommerceSettingsController()` | Provides access to CommerceSettings controller. | `CommerceSettingsController` |
| `getPaymentsAPISGController()` | Provides access to PaymentsAPISG controller. | `PaymentsAPISGController` |
| `getPaymentsAPIINController()` | Provides access to PaymentsAPIIN controller. | `PaymentsAPIINController` |
| `getQRcodesController()` | Provides access to QRcodes controller. | `QRcodesController` |
| `getBusinessPortfolioController()` | Provides access to BusinessPortfolio controller. | `BusinessPortfolioController` |
| `getAnalyticsController()` | Provides access to Analytics controller. | `AnalyticsController` |
| `getBillingController()` | Provides access to Billing controller. | `BillingController` |
| `getOnPremAccountMigrationController()` | Provides access to OnPremAccountMigration controller. | `OnPremAccountMigrationController` |
| `getBlockUsersController()` | Provides access to BlockUsers controller. | `BlockUsersController` |
| `getBusinessComplianceController()` | Provides access to BusinessCompliance controller. | `BusinessComplianceController` |
| `getExamplesController()` | Provides access to Examples controller. | `ExamplesController` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getVersion()` | version value. | `String` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getBearerAuthCredentials()` | The credentials to use with BearerAuth. | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

