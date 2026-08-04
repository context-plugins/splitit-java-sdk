
# Initiate Redirection Endpoints Model

*This model accepts additional fields of type Object.*

## Structure

`InitiateRedirectionEndpointsModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Succeeded` | `String` | Optional | - | String getSucceeded() | setSucceeded(String succeeded) |
| `Failed` | `String` | Optional | - | String getFailed() | setFailed(String failed) |
| `Cancel` | `String` | Optional | - | String getCancel() | setCancel(String cancel) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.InitiateRedirectionEndpointsModel;
import java.io.IOException;

InitiateRedirectionEndpointsModel initiateRedirectionEndpointsModel = new InitiateRedirectionEndpointsModel.Builder()
    .succeeded("Succeeded8")
    .failed("Failed8")
    .cancel("Cancel4")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

