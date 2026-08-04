
# Installment Plan Search Response

*This model accepts additional fields of type Object.*

## Structure

`InstallmentPlanSearchResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PlanList` | [`List<SearchInstallmentPlanResponseItem>`](../../doc/models/search-installment-plan-response-item.md) | Optional | - | List<SearchInstallmentPlanResponseItem> getPlanList() | setPlanList(List<SearchInstallmentPlanResponseItem> planList) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.DateTimeHelper;
import com.splitit.sandbox.webapiv3.models.InstallmentPlanSearchResponse;
import com.splitit.sandbox.webapiv3.models.PlanStatus;
import com.splitit.sandbox.webapiv3.models.PurchaseMethod;
import com.splitit.sandbox.webapiv3.models.SearchInstallmentPlanResponseItem;
import java.io.IOException;
import java.util.Arrays;

InstallmentPlanSearchResponse installmentPlanSearchResponse = new InstallmentPlanSearchResponse.Builder()
    .planList(Arrays.asList(
        new SearchInstallmentPlanResponseItem.Builder(
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
            PlanStatus.CANCELED
        )
        .installmentPlanNumber("InstallmentPlanNumber0")
        .refOrderNumber("RefOrderNumber0")
        .purchaseMethod(PurchaseMethod.ECOMMERCE)
        .currency("Currency4")
        .originalAmount(22.84D)
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ))
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

