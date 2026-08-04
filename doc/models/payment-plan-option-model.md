
# Payment Plan Option Model

*This model accepts additional fields of type Object.*

## Structure

`PaymentPlanOptionModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `NumberOfInstallments` | `int` | Required | - | int getNumberOfInstallments() | setNumberOfInstallments(int numberOfInstallments) |
| `FirstInstallmentAmount` | `double` | Required | - | double getFirstInstallmentAmount() | setFirstInstallmentAmount(double firstInstallmentAmount) |
| `InstallmentAmount` | `double` | Required | - | double getInstallmentAmount() | setInstallmentAmount(double installmentAmount) |
| `LastInstallmentAmount` | `double` | Required | - | double getLastInstallmentAmount() | setLastInstallmentAmount(double lastInstallmentAmount) |
| `Links` | [`LinksModel`](../../doc/models/links-model.md) | Optional | - | LinksModel getLinks() | setLinks(LinksModel links) |
| `TermsAndConditionsBrief` | `String` | Optional | - | String getTermsAndConditionsBrief() | setTermsAndConditionsBrief(String termsAndConditionsBrief) |
| `InstallmentFrequency` | `String` | Optional | - | String getInstallmentFrequency() | setInstallmentFrequency(String installmentFrequency) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.LinksModel;
import com.splitit.sandbox.webapiv3.models.PaymentPlanOptionModel;
import java.io.IOException;

PaymentPlanOptionModel paymentPlanOptionModel = new PaymentPlanOptionModel.Builder(
    12,
    1.14D,
    187.82D,
    232.38D
)
.links(new LinksModel.Builder()
        .privacyPolicyUrl("PrivacyPolicyUrl8")
        .termsAndConditionsUrl("TermsAndConditionsUrl4")
        .learnMoreUrl("LearnMoreUrl8")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
.termsAndConditionsBrief("TermsAndConditionsBrief4")
.installmentFrequency("InstallmentFrequency0")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

