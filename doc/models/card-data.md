
# Card Data

*This model accepts additional fields of type Object.*

## Structure

`CardData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CardHolderFullName` | `String` | Optional | - | String getCardHolderFullName() | setCardHolderFullName(String cardHolderFullName) |
| `CardNumber` | `String` | Optional | - | String getCardNumber() | setCardNumber(String cardNumber) |
| `CardExpYear` | `String` | Optional | - | String getCardExpYear() | setCardExpYear(String cardExpYear) |
| `CardExpMonth` | `String` | Optional | - | String getCardExpMonth() | setCardExpMonth(String cardExpMonth) |
| `CardCvv` | `String` | Optional | - | String getCardCvv() | setCardCvv(String cardCvv) |
| `CardBrand` | [`CardBrand`](../../doc/models/card-brand.md) | Optional | - | CardBrand getCardBrand() | setCardBrand(CardBrand cardBrand) |
| `CardType` | [`CardType`](../../doc/models/card-type.md) | Optional | - | CardType getCardType() | setCardType(CardType cardType) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.CardData;
import java.io.IOException;

CardData cardData = new CardData.Builder()
    .cardHolderFullName("CardHolderFullName4")
    .cardNumber("CardNumber8")
    .cardExpYear("CardExpYear0")
    .cardExpMonth("CardExpMonth6")
    .cardCvv("CardCvv4")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

