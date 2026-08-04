
# Installment Plan Initiate Request

*This model accepts additional fields of type Object.*

## Structure

`InstallmentPlanInitiateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AutoCapture` | `Boolean` | Optional | - | Boolean getAutoCapture() | setAutoCapture(Boolean autoCapture) |
| `Attempt3DSecure` | `Boolean` | Optional | - | Boolean getAttempt3DSecure() | setAttempt3DSecure(Boolean attempt3DSecure) |
| `Shopper` | [`ShopperData`](../../doc/models/shopper-data.md) | Optional | - | ShopperData getShopper() | setShopper(ShopperData shopper) |
| `PlanData` | [`PlanDataModel`](../../doc/models/plan-data-model.md) | Optional | - | PlanDataModel getPlanData() | setPlanData(PlanDataModel planData) |
| `BillingAddress` | [`AddressDataModel`](../../doc/models/address-data-model.md) | Optional | - | AddressDataModel getBillingAddress() | setBillingAddress(AddressDataModel billingAddress) |
| `RedirectUrls` | [`InitiateRedirectionEndpointsModel`](../../doc/models/initiate-redirection-endpoints-model.md) | Optional | - | InitiateRedirectionEndpointsModel getRedirectUrls() | setRedirectUrls(InitiateRedirectionEndpointsModel redirectUrls) |
| `UxSettings` | [`UxSettingsModel`](../../doc/models/ux-settings-model.md) | Optional | - | UxSettingsModel getUxSettings() | setUxSettings(UxSettingsModel uxSettings) |
| `EventsEndpoints` | [`EventsEndpointsModel`](../../doc/models/events-endpoints-model.md) | Optional | - | EventsEndpointsModel getEventsEndpoints() | setEventsEndpoints(EventsEndpointsModel eventsEndpoints) |
| `ProcessingData` | [`ProcessingData`](../../doc/models/processing-data.md) | Optional | - | ProcessingData getProcessingData() | setProcessingData(ProcessingData processingData) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.AddressDataModel;
import com.splitit.sandbox.webapiv3.models.InstallmentPlanInitiateRequest;
import com.splitit.sandbox.webapiv3.models.PlanDataModel;
import com.splitit.sandbox.webapiv3.models.PurchaseMethod;
import com.splitit.sandbox.webapiv3.models.ShopperData;
import java.io.IOException;
import java.util.LinkedHashMap;

InstallmentPlanInitiateRequest installmentPlanInitiateRequest = new InstallmentPlanInitiateRequest.Builder()
    .autoCapture(false)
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
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

