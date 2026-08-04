
# Events Endpoints Model

*This model accepts additional fields of type Object.*

## Structure

`EventsEndpointsModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CreateSucceeded` | `String` | Optional | - | String getCreateSucceeded() | setCreateSucceeded(String createSucceeded) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.EventsEndpointsModel;
import java.io.IOException;

EventsEndpointsModel eventsEndpointsModel = new EventsEndpointsModel.Builder()
    .createSucceeded("CreateSucceeded4")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

