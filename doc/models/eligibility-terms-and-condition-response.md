
# Eligibility Terms and Condition Response

*This model accepts additional fields of type Object.*

## Structure

`EligibilityTermsAndConditionResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TermsAndConditions` | `String` | Optional | - | String getTermsAndConditions() | setTermsAndConditions(String termsAndConditions) |
| `PrivacyPolicy` | `String` | Optional | - | String getPrivacyPolicy() | setPrivacyPolicy(String privacyPolicy) |
| `Provider` | `String` | Optional | - | String getProvider() | setProvider(String provider) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.EligibilityTermsAndConditionResponse;
import java.io.IOException;

EligibilityTermsAndConditionResponse eligibilityTermsAndConditionResponse = new EligibilityTermsAndConditionResponse.Builder()
    .termsAndConditions("TermsAndConditions0")
    .privacyPolicy("PrivacyPolicy0")
    .provider("Provider6")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

