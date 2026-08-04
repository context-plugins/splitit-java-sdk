
# Bluesnap Vaulted Shopper Token

*This model accepts additional fields of type Object.*

## Structure

`BluesnapVaultedShopperToken`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Token` | `String` | Optional | - | String getToken() | setToken(String token) |
| `Last4Digit` | `String` | Optional | - | String getLast4Digit() | setLast4Digit(String last4Digit) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.BluesnapVaultedShopperToken;
import java.io.IOException;

BluesnapVaultedShopperToken bluesnapVaultedShopperToken = new BluesnapVaultedShopperToken.Builder()
    .token("Token0")
    .last4Digit("Last4Digit2")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

