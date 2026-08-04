
# Links Model

*This model accepts additional fields of type Object.*

## Structure

`LinksModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PrivacyPolicyUrl` | `String` | Optional | - | String getPrivacyPolicyUrl() | setPrivacyPolicyUrl(String privacyPolicyUrl) |
| `TermsAndConditionsUrl` | `String` | Optional | - | String getTermsAndConditionsUrl() | setTermsAndConditionsUrl(String termsAndConditionsUrl) |
| `LearnMoreUrl` | `String` | Optional | - | String getLearnMoreUrl() | setLearnMoreUrl(String learnMoreUrl) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.LinksModel;
import java.io.IOException;

LinksModel linksModel = new LinksModel.Builder()
    .privacyPolicyUrl("PrivacyPolicyUrl2")
    .termsAndConditionsUrl("TermsAndConditionsUrl8")
    .learnMoreUrl("LearnMoreUrl2")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

