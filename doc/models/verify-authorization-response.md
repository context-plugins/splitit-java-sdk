
# Verify Authorization Response

*This model accepts additional fields of type Object.*

## Structure

`VerifyAuthorizationResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `IsAuthorized` | `boolean` | Required | - | boolean getIsAuthorized() | setIsAuthorized(boolean isAuthorized) |
| `AuthorizationAmount` | `Double` | Optional | - | Double getAuthorizationAmount() | setAuthorizationAmount(Double authorizationAmount) |
| `Authorization` | [`AuthorizationModel`](../../doc/models/authorization-model.md) | Optional | - | AuthorizationModel getAuthorization() | setAuthorization(AuthorizationModel authorization) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.DateTimeHelper;
import com.splitit.sandbox.webapiv3.models.AuthorizationModel;
import com.splitit.sandbox.webapiv3.models.GwAuthorizationStatus;
import com.splitit.sandbox.webapiv3.models.VerifyAuthorizationResponse;
import java.io.IOException;

VerifyAuthorizationResponse verifyAuthorizationResponse = new VerifyAuthorizationResponse.Builder(
    false
)
.authorizationAmount(59.02D)
.authorization(new AuthorizationModel.Builder(
        GwAuthorizationStatus.CANCELED
    )
    .date(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
    .splititErrorResultCode("SplititErrorResultCode4")
    .gatewayTransactionId("GatewayTransactionID0")
    .gatewayResultCode("GatewayResultCode2")
    .gatewayResultMessage("GatewayResultMessage8")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

