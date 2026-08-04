
# Three Ds Data

*This model accepts additional fields of type Object.*

## Structure

`ThreeDsData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Eci` | `String` | Optional | - | String getEci() | setEci(String eci) |
| `Cavv` | `String` | Optional | - | String getCavv() | setCavv(String cavv) |
| `Xid` | `String` | Optional | - | String getXid() | setXid(String xid) |
| `DirectoryServerTxnId` | `String` | Optional | - | String getDirectoryServerTxnId() | setDirectoryServerTxnId(String directoryServerTxnId) |
| `ThreeDsVersion` | `String` | Optional | - | String getThreeDsVersion() | setThreeDsVersion(String threeDsVersion) |
| `TransactionId` | `String` | Optional | - | String getTransactionId() | setTransactionId(String transactionId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.ThreeDsData;
import java.io.IOException;

ThreeDsData threeDsData = new ThreeDsData.Builder()
    .eci("ECI6")
    .cavv("CAVV4")
    .xid("XID8")
    .directoryServerTxnId("DirectoryServerTxnId6")
    .threeDsVersion("ThreeDSVersion2")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

