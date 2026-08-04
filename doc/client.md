
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](../doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |
| oauth2SandboxCredentials | [`Oauth2SandboxCredentials`](auth/oauth-2-client-credentials-grant.md) | The Credentials Setter for OAuth 2 Client Credentials Grant |
| oauth2ProductionCredentials | [`Oauth2ProductionCredentials`](auth/oauth-2-client-credentials-grant-1.md) | The Credentials Setter for OAuth 2 Client Credentials Grant |

The API client can be initialized as follows:

```java
import com.splitit.sandbox.webapiv3.Environment;
import com.splitit.sandbox.webapiv3.SplititWebApiV3Client;
import com.splitit.sandbox.webapiv3.authentication.Oauth2ProductionModel;
import com.splitit.sandbox.webapiv3.authentication.Oauth2SandboxModel;
import com.splitit.sandbox.webapiv3.exceptions.ApiException;
import com.splitit.sandbox.webapiv3.http.response.ApiResponse;
import com.splitit.sandbox.webapiv3.models.OauthScopeOauth2Production;
import com.splitit.sandbox.webapiv3.models.OauthScopeOauth2Sandbox;
import com.splitit.sandbox.webapiv3.models.OauthToken;
import java.io.IOException;
import java.util.Arrays;
import org.slf4j.event.Level;

public class Program {
    public static void main(String[] args) {
        SplititWebApiV3Client client = new SplititWebApiV3Client.Builder()
            .loggingConfig(builder -> builder
                    .level(Level.DEBUG)
                    .requestConfig(logConfigBuilder -> logConfigBuilder.body(true))
                    .responseConfig(logConfigBuilder -> logConfigBuilder.headers(true)))
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .oauth2SandboxCredentials(new Oauth2SandboxModel.Builder(
                    "OAuthClientId",
                    "OAuthClientSecret"
                )
                .oauthScopes(Arrays.asList(
                        OauthScopeOauth2Sandbox.API_V3
                    ))
                .build())
            .oauth2ProductionCredentials(new Oauth2ProductionModel.Builder(
                    "OAuthClientId",
                    "OAuthClientSecret"
                )
                .oauthScopes(Arrays.asList(
                        OauthScopeOauth2Production.API_V3
                    ))
                .build())
            .environment(Environment.PRODUCTION)
            .build();

    }
}
```

## splitit-web-api-v3Client Class

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

### Apis

| Name | Description | Return Type |
|  --- | --- | --- |
| `getInstallmentPlanApi()` | Provides access to InstallmentPlan controller. | `InstallmentPlanApi` |
| `getOauthAuthorizationApi()` | Provides access to OauthAuthorization controller. | `OauthAuthorizationApi` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getLoggingConfig()` | Logging Configuration instance. | [`ReadonlyLoggingConfiguration`](../doc/api-logging-configuration.md) |
| `getOauth2SandboxCredentials()` | The credentials to use with Oauth2Sandbox. | [`Oauth2SandboxCredentials`](auth/oauth-2-client-credentials-grant.md) |
| `getOauth2ProductionCredentials()` | The credentials to use with Oauth2Production. | [`Oauth2ProductionCredentials`](auth/oauth-2-client-credentials-grant-1.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

