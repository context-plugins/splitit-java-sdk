
# Error Extended

*This model accepts additional fields of type Object.*

## Structure

`ErrorExtended`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Code` | `String` | Optional | - | String getCode() | setCode(String code) |
| `Message` | `String` | Optional | - | String getMessage() | setMessage(String message) |
| `AdditionalInfo` | `String` | Optional | - | String getAdditionalInfo() | setAdditionalInfo(String additionalInfo) |
| `ExtraData` | `Map<String, String>` | Optional | - | Map<String, String> getExtraData() | setExtraData(Map<String, String> extraData) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.ErrorExtended;
import java.io.IOException;
import java.util.LinkedHashMap;

ErrorExtended errorExtended = new ErrorExtended.Builder()
    .code("Code4")
    .message("Message0")
    .additionalInfo("AdditionalInfo4")
    .extraData(new LinkedHashMap<String, String>() {{
        put("key0", "ExtraData4");
        put("key1", "ExtraData5");
        put("key2", "ExtraData6");
    }})
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

