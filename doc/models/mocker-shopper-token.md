
# Mocker Shopper Token

*This model accepts additional fields of type Object.*

## Structure

`MockerShopperToken`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Token` | `String` | Optional | - | String getToken() | setToken(String token) |
| `Last4Digit` | `String` | Optional | - | String getLast4Digit() | setLast4Digit(String last4Digit) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.MockerShopperToken;
import java.io.IOException;

MockerShopperToken mockerShopperToken = new MockerShopperToken.Builder()
    .token("Token2")
    .last4Digit("Last4Digit4")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

