
# Three Ds Redirect Data V3

*This model accepts additional fields of type Object.*

## Structure

`ThreeDsRedirectDataV3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Url` | `String` | Optional | - | String getUrl() | setUrl(String url) |
| `Verb` | `String` | Optional | - | String getVerb() | setVerb(String verb) |
| `Params` | `Map<String, String>` | Optional | - | Map<String, String> getParams() | setParams(Map<String, String> params) |
| `ClientRedirectUrl` | `String` | Optional | - | String getClientRedirectUrl() | setClientRedirectUrl(String clientRedirectUrl) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.ThreeDsRedirectDataV3;
import java.io.IOException;
import java.util.LinkedHashMap;

ThreeDsRedirectDataV3 threeDsRedirectDataV3 = new ThreeDsRedirectDataV3.Builder()
    .url("Url0")
    .verb("Verb4")
    .params(new LinkedHashMap<String, String>() {{
        put("key0", "Params8");
        put("key1", "Params9");
    }})
    .clientRedirectUrl("ClientRedirectUrl0")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

