
# Payment Info

*This model accepts additional fields of type Object.*

## Structure

`PaymentInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CardBin` | `String` | Optional | - | String getCardBin() | setCardBin(String cardBin) |
| `CardType` | [`CardType`](../../doc/models/card-type.md) | Optional | - | CardType getCardType() | setCardType(CardType cardType) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.CardType;
import com.splitit.sandbox.webapiv3.models.PaymentInfo;
import java.io.IOException;

PaymentInfo paymentInfo = new PaymentInfo.Builder()
    .cardBin("CardBin8")
    .cardType(CardType.CHARGE)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

