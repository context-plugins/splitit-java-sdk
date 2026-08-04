
# Authorization Model

*This model accepts additional fields of type Object.*

## Structure

`AuthorizationModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Status` | [`GwAuthorizationStatus`](../../doc/models/gw-authorization-status.md) | Required | - | GwAuthorizationStatus getStatus() | setStatus(GwAuthorizationStatus status) |
| `Date` | `LocalDateTime` | Optional | - | LocalDateTime getDate() | setDate(LocalDateTime date) |
| `SplititErrorResultCode` | `String` | Optional | - | String getSplititErrorResultCode() | setSplititErrorResultCode(String splititErrorResultCode) |
| `GatewayTransactionId` | `String` | Optional | - | String getGatewayTransactionId() | setGatewayTransactionId(String gatewayTransactionId) |
| `GatewayResultCode` | `String` | Optional | - | String getGatewayResultCode() | setGatewayResultCode(String gatewayResultCode) |
| `GatewayResultMessage` | `String` | Optional | - | String getGatewayResultMessage() | setGatewayResultMessage(String gatewayResultMessage) |
| `ThreeDsRedirect` | [`ThreeDsRedirectDataV3`](../../doc/models/three-ds-redirect-data-v3.md) | Optional | - | ThreeDsRedirectDataV3 getThreeDsRedirect() | setThreeDsRedirect(ThreeDsRedirectDataV3 threeDsRedirect) |
| `Cavv` | `String` | Optional | - | String getCavv() | setCavv(String cavv) |
| `Eci` | `String` | Optional | - | String getEci() | setEci(String eci) |
| `GatewaySourceResponse` | `String` | Optional | - | String getGatewaySourceResponse() | setGatewaySourceResponse(String gatewaySourceResponse) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.DateTimeHelper;
import com.splitit.sandbox.webapiv3.models.AuthorizationModel;
import com.splitit.sandbox.webapiv3.models.GwAuthorizationStatus;
import java.io.IOException;

AuthorizationModel authorizationModel = new AuthorizationModel.Builder(
    GwAuthorizationStatus.NA
)
.date(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
.splititErrorResultCode("SplititErrorResultCode2")
.gatewayTransactionId("GatewayTransactionID8")
.gatewayResultCode("GatewayResultCode4")
.gatewayResultMessage("GatewayResultMessage0")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

