
# Check Installments Eligibility Request

*This model accepts additional fields of type Object.*

## Structure

`CheckInstallmentsEligibilityRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PlanData` | [`PlanData`](../../doc/models/plan-data.md) | Optional | - | PlanData getPlanData() | setPlanData(PlanData planData) |
| `CardDetails` | [`CardData`](../../doc/models/card-data.md) | Optional | - | CardData getCardDetails() | setCardDetails(CardData cardDetails) |
| `BillingAddress` | [`AddressData`](../../doc/models/address-data.md) | Optional | - | AddressData getBillingAddress() | setBillingAddress(AddressData billingAddress) |
| `ShopperIdentifier` | `String` | Optional | - | String getShopperIdentifier() | setShopperIdentifier(String shopperIdentifier) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.AddressData;
import com.splitit.sandbox.webapiv3.models.CardData;
import com.splitit.sandbox.webapiv3.models.CheckInstallmentsEligibilityRequest;
import com.splitit.sandbox.webapiv3.models.PlanData;
import com.splitit.sandbox.webapiv3.models.PurchaseMethod;
import java.io.IOException;
import java.util.Arrays;

CheckInstallmentsEligibilityRequest checkInstallmentsEligibilityRequest = new CheckInstallmentsEligibilityRequest.Builder()
    .planData(new PlanData.Builder(
        109.44D,
        2,
        PurchaseMethod.PHONEORDER
    )
    .terminalId("TerminalId8")
    .firstInstallmentAmount(11.28D)
    .currency("Currency6")
    .refOrderNumber("RefOrderNumber2")
    .allowedInstallmentOptions(Arrays.asList(
            46,
            47
        ))
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
    .cardDetails(new CardData.Builder()
        .cardHolderFullName("CardHolderFullName8")
        .cardNumber("CardNumber2")
        .cardExpYear("CardExpYear4")
        .cardExpMonth("CardExpMonth0")
        .cardCvv("CardCvv8")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
    .billingAddress(new AddressData.Builder()
        .addressLine("AddressLine0")
        .addressLine2("AddressLine26")
        .city("City4")
        .country("Country0")
        .state("State2")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
    .shopperIdentifier("ShopperIdentifier4")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

