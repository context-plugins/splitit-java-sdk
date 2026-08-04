
# Processing Data

*This model accepts additional fields of type Object.*

## Structure

`ProcessingData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AttemptThreeDSecured` | `Boolean` | Optional | - | Boolean getAttemptThreeDSecured() | setAttemptThreeDSecured(Boolean attemptThreeDSecured) |
| `SoftDescriptor` | `String` | Optional | - | String getSoftDescriptor() | setSoftDescriptor(String softDescriptor) |
| `ThreeDsData` | [`ThreeDsData`](../../doc/models/three-ds-data.md) | Optional | - | ThreeDsData getThreeDsData() | setThreeDsData(ThreeDsData threeDsData) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.ProcessingData;
import com.splitit.sandbox.webapiv3.models.ThreeDsData;
import java.io.IOException;

ProcessingData processingData = new ProcessingData.Builder()
    .attemptThreeDSecured(false)
    .softDescriptor("SoftDescriptor2")
    .threeDsData(new ThreeDsData.Builder()
        .eci("ECI6")
        .cavv("CAVV4")
        .xid("XID8")
        .directoryServerTxnId("DirectoryServerTxnId6")
        .threeDsVersion("ThreeDSVersion2")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

