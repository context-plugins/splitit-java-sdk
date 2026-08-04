
# Payment Method Model

*This model accepts additional fields of type Object.*

## Structure

`PaymentMethodModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`PaymentMethodType`](../../doc/models/payment-method-type.md) | Required | - | PaymentMethodType getType() | setType(PaymentMethodType type) |
| `Card` | [`CardData`](../../doc/models/card-data.md) | Optional | - | CardData getCard() | setCard(CardData card) |
| `Token` | `String` | Optional | - | String getToken() | setToken(String token) |
| `BluesnapVaultedShopperToken` | [`BluesnapVaultedShopperToken`](../../doc/models/bluesnap-vaulted-shopper-token.md) | Optional | - | BluesnapVaultedShopperToken getBluesnapVaultedShopperToken() | setBluesnapVaultedShopperToken(BluesnapVaultedShopperToken bluesnapVaultedShopperToken) |
| `MockerShopperToken` | [`MockerShopperToken`](../../doc/models/mocker-shopper-token.md) | Optional | - | MockerShopperToken getMockerShopperToken() | setMockerShopperToken(MockerShopperToken mockerShopperToken) |
| `SpreedlyToken` | [`SpreedlyToken`](../../doc/models/spreedly-token.md) | Optional | - | SpreedlyToken getSpreedlyToken() | setSpreedlyToken(SpreedlyToken spreedlyToken) |
| `CardPar` | `String` | Optional | - | String getCardPar() | setCardPar(String cardPar) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.BluesnapVaultedShopperToken;
import com.splitit.sandbox.webapiv3.models.CardData;
import com.splitit.sandbox.webapiv3.models.MockerShopperToken;
import com.splitit.sandbox.webapiv3.models.PaymentMethodModel;
import com.splitit.sandbox.webapiv3.models.PaymentMethodType;
import com.splitit.sandbox.webapiv3.models.SpreedlyToken;
import java.io.IOException;

PaymentMethodModel paymentMethodModel = new PaymentMethodModel.Builder(
    PaymentMethodType.SPREEDLYTOKEN
)
.card(new CardData.Builder()
        .cardHolderFullName("CardHolderFullName8")
        .cardNumber("CardNumber2")
        .cardExpYear("CardExpYear4")
        .cardExpMonth("CardExpMonth0")
        .cardCvv("CardCvv8")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
.token("Token2")
.bluesnapVaultedShopperToken(new BluesnapVaultedShopperToken.Builder()
        .token("Token4")
        .last4Digit("Last4Digit6")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
.mockerShopperToken(new MockerShopperToken.Builder()
        .token("Token0")
        .last4Digit("Last4Digit8")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
.spreedlyToken(new SpreedlyToken.Builder()
        .token("Token0")
        .last4Digit("Last4Digit8")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

