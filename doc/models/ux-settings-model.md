
# Ux Settings Model

*This model accepts additional fields of type Object.*

## Structure

`UxSettingsModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DisplayedInstallmentOptions` | `List<Integer>` | Optional | - | List<Integer> getDisplayedInstallmentOptions() | setDisplayedInstallmentOptions(List<Integer> displayedInstallmentOptions) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.UxSettingsModel;
import java.io.IOException;
import java.util.Arrays;

UxSettingsModel uxSettingsModel = new UxSettingsModel.Builder()
    .displayedInstallmentOptions(Arrays.asList(
        215,
        214,
        213
    ))
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

