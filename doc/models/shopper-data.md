
# Shopper Data

*This model accepts additional fields of type Object.*

## Structure

`ShopperData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FullName` | `String` | Optional | - | String getFullName() | setFullName(String fullName) |
| `Email` | `String` | Optional | - | String getEmail() | setEmail(String email) |
| `PhoneNumber` | `String` | Optional | - | String getPhoneNumber() | setPhoneNumber(String phoneNumber) |
| `Culture` | `String` | Optional | - | String getCulture() | setCulture(String culture) |
| `ExternalId` | `String` | Optional | - | String getExternalId() | setExternalId(String externalId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.ShopperData;
import java.io.IOException;

ShopperData shopperData = new ShopperData.Builder()
    .fullName("FullName8")
    .email("Email8")
    .phoneNumber("PhoneNumber8")
    .culture("Culture2")
    .externalId("ExternalId4")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

