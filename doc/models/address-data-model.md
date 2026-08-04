
# Address Data Model

*This model accepts additional fields of type Object.*

## Structure

`AddressDataModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AddressLine1` | `String` | Optional | - | String getAddressLine1() | setAddressLine1(String addressLine1) |
| `AddressLine2` | `String` | Optional | - | String getAddressLine2() | setAddressLine2(String addressLine2) |
| `City` | `String` | Optional | - | String getCity() | setCity(String city) |
| `Country` | `String` | Optional | - | String getCountry() | setCountry(String country) |
| `State` | `String` | Optional | - | String getState() | setState(String state) |
| `Zip` | `String` | Optional | - | String getZip() | setZip(String zip) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.AddressDataModel;
import java.io.IOException;

AddressDataModel addressDataModel = new AddressDataModel.Builder()
    .addressLine1("AddressLine16")
    .addressLine2("AddressLine28")
    .city("City6")
    .country("Country2")
    .state("State0")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

