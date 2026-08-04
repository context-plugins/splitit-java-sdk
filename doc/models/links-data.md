
# Links Data

*This model accepts additional fields of type Object.*

## Structure

`LinksData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Checkout` | `String` | Optional | - | String getCheckout() | setCheckout(String checkout) |
| `LearnMore` | `String` | Optional | - | String getLearnMore() | setLearnMore(String learnMore) |
| `TermsConditions` | `String` | Optional | - | String getTermsConditions() | setTermsConditions(String termsConditions) |
| `PrivacyPolicy` | `String` | Optional | - | String getPrivacyPolicy() | setPrivacyPolicy(String privacyPolicy) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.LinksData;
import java.io.IOException;

LinksData linksData = new LinksData.Builder()
    .checkout("Checkout6")
    .learnMore("LearnMore6")
    .termsConditions("TermsConditions4")
    .privacyPolicy("PrivacyPolicy2")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

