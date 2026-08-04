
# Redirection Endpoints Model

*This model accepts additional fields of type Object.*

## Structure

`RedirectionEndpointsModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AuthorizeSucceeded` | `String` | Optional | - | String getAuthorizeSucceeded() | setAuthorizeSucceeded(String authorizeSucceeded) |
| `Succeeded` | `String` | Optional | - | String getSucceeded() | setSucceeded(String succeeded) |
| `AuthorizeFailed` | `String` | Optional | - | String getAuthorizeFailed() | setAuthorizeFailed(String authorizeFailed) |
| `Failed` | `String` | Optional | - | String getFailed() | setFailed(String failed) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.RedirectionEndpointsModel;
import java.io.IOException;

RedirectionEndpointsModel redirectionEndpointsModel = new RedirectionEndpointsModel.Builder()
    .authorizeSucceeded("AuthorizeSucceeded8")
    .succeeded("Succeeded0")
    .authorizeFailed("AuthorizeFailed4")
    .failed("Failed0")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

