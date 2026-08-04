
# Identifier Contract

*This model accepts additional fields of type Object.*

## Structure

`IdentifierContract`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RefOrderNumber` | `String` | Optional | - | String getRefOrderNumber() | setRefOrderNumber(String refOrderNumber) |
| `InstallmentPlanNumber` | `String` | Optional | - | String getInstallmentPlanNumber() | setInstallmentPlanNumber(String installmentPlanNumber) |
| `ExtendedParams` | `Map<String, String>` | Optional | - | Map<String, String> getExtendedParams() | setExtendedParams(Map<String, String> extendedParams) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.IdentifierContract;
import java.io.IOException;
import java.util.LinkedHashMap;

IdentifierContract identifierContract = new IdentifierContract.Builder()
    .refOrderNumber("RefOrderNumber8")
    .installmentPlanNumber("InstallmentPlanNumber8")
    .extendedParams(new LinkedHashMap<String, String>() {{
        put("key0", "ExtendedParams2");
    }})
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

