
# Installments Eligibility Response

*This model accepts additional fields of type Object.*

## Structure

`InstallmentsEligibilityResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `InstallmentProvider` | `String` | Optional | - | String getInstallmentProvider() | setInstallmentProvider(String installmentProvider) |
| `PaymentPlanOptions` | [`List<PaymentPlanOptionModel>`](../../doc/models/payment-plan-option-model.md) | Optional | - | List<PaymentPlanOptionModel> getPaymentPlanOptions() | setPaymentPlanOptions(List<PaymentPlanOptionModel> paymentPlanOptions) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.InstallmentsEligibilityResponse;
import com.splitit.sandbox.webapiv3.models.LinksModel;
import com.splitit.sandbox.webapiv3.models.PaymentPlanOptionModel;
import java.io.IOException;
import java.util.Arrays;

InstallmentsEligibilityResponse installmentsEligibilityResponse = new InstallmentsEligibilityResponse.Builder()
    .installmentProvider("InstallmentProvider6")
    .paymentPlanOptions(Arrays.asList(
        new PaymentPlanOptionModel.Builder(
            64,
            177.02D,
            107.7D,
            56.5D
        )
        .links(new LinksModel.Builder()
                .privacyPolicyUrl("PrivacyPolicyUrl8")
                .termsAndConditionsUrl("TermsAndConditionsUrl4")
                .learnMoreUrl("LearnMoreUrl8")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build())
        .termsAndConditionsBrief("TermsAndConditionsBrief6")
        .installmentFrequency("InstallmentFrequency2")
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ))
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

