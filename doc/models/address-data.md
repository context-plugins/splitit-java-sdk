
# Address Data

*This model accepts additional fields of type Object.*

## Structure

`AddressData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AddressLine` | `String` | Optional | - | String getAddressLine() | setAddressLine(String addressLine) |
| `AddressLine2` | `String` | Optional | - | String getAddressLine2() | setAddressLine2(String addressLine2) |
| `City` | `String` | Optional | - | String getCity() | setCity(String city) |
| `Country` | `String` | Optional | - | String getCountry() | setCountry(String country) |
| `State` | `String` | Optional | - | String getState() | setState(String state) |
| `Zip` | `String` | Optional | - | String getZip() | setZip(String zip) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.AddressData;
import java.io.IOException;

AddressData addressData = new AddressData.Builder()
    .addressLine("AddressLine6")
    .addressLine2("AddressLine22")
    .city("City0")
    .country("Country6")
    .state("State6")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

