
# Installment Plan Create Request

*This model accepts additional fields of type Object.*

## Structure

`InstallmentPlanCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AutoCapture` | `boolean` | Required | - | boolean getAutoCapture() | setAutoCapture(boolean autoCapture) |
| `Attempt3DSecure` | `Boolean` | Optional | - | Boolean getAttempt3DSecure() | setAttempt3DSecure(Boolean attempt3DSecure) |
| `TermsAndConditionsAccepted` | `boolean` | Required | - | boolean getTermsAndConditionsAccepted() | setTermsAndConditionsAccepted(boolean termsAndConditionsAccepted) |
| `Shopper` | [`ShopperData`](../../doc/models/shopper-data.md) | Optional | - | ShopperData getShopper() | setShopper(ShopperData shopper) |
| `PlanData` | [`PlanDataModel`](../../doc/models/plan-data-model.md) | Optional | - | PlanDataModel getPlanData() | setPlanData(PlanDataModel planData) |
| `BillingAddress` | [`AddressDataModel`](../../doc/models/address-data-model.md) | Optional | - | AddressDataModel getBillingAddress() | setBillingAddress(AddressDataModel billingAddress) |
| `PaymentMethod` | [`PaymentMethodModel`](../../doc/models/payment-method-model.md) | Optional | - | PaymentMethodModel getPaymentMethod() | setPaymentMethod(PaymentMethodModel paymentMethod) |
| `RedirectUrls` | [`RedirectionEndpointsModel`](../../doc/models/redirection-endpoints-model.md) | Optional | - | RedirectionEndpointsModel getRedirectUrls() | setRedirectUrls(RedirectionEndpointsModel redirectUrls) |
| `ProcessingData` | [`ProcessingData`](../../doc/models/processing-data.md) | Optional | - | ProcessingData getProcessingData() | setProcessingData(ProcessingData processingData) |
| `EventsEndpoints` | [`EventsEndpointsModel`](../../doc/models/events-endpoints-model.md) | Optional | - | EventsEndpointsModel getEventsEndpoints() | setEventsEndpoints(EventsEndpointsModel eventsEndpoints) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.AddressDataModel;
import com.splitit.sandbox.webapiv3.models.BluesnapVaultedShopperToken;
import com.splitit.sandbox.webapiv3.models.CardData;
import com.splitit.sandbox.webapiv3.models.InstallmentPlanCreateRequest;
import com.splitit.sandbox.webapiv3.models.MockerShopperToken;
import com.splitit.sandbox.webapiv3.models.PaymentMethodModel;
import com.splitit.sandbox.webapiv3.models.PaymentMethodType;
import com.splitit.sandbox.webapiv3.models.PlanDataModel;
import com.splitit.sandbox.webapiv3.models.PurchaseMethod;
import com.splitit.sandbox.webapiv3.models.ShopperData;
import com.splitit.sandbox.webapiv3.models.SpreedlyToken;
import java.io.IOException;
import java.util.LinkedHashMap;

InstallmentPlanCreateRequest installmentPlanCreateRequest = new InstallmentPlanCreateRequest.Builder(
    false,
    false
)
.attempt3DSecure(false)
.shopper(new ShopperData.Builder()
        .fullName("FullName2")
        .email("Email4")
        .phoneNumber("PhoneNumber2")
        .culture("Culture6")
        .externalId("ExternalId8")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
.planData(new PlanDataModel.Builder(
        109.44D,
        PurchaseMethod.PHONEORDER
    )
    .currency("Currency6")
    .numberOfInstallments(2)
    .terminalId("TerminalId8")
    .refOrderNumber("RefOrderNumber2")
    .extendedParams(new LinkedHashMap<String, String>() {{
            put("key0", "ExtendedParams4");
            put("key1", "ExtendedParams5");
        }})
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.billingAddress(new AddressDataModel.Builder()
        .addressLine1("AddressLine12")
        .addressLine2("AddressLine26")
        .city("City4")
        .country("Country0")
        .state("State2")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
.paymentMethod(new PaymentMethodModel.Builder(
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
    .token("Token8")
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
    .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

