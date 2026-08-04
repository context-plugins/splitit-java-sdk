
# Installment Plan Update Response

*This model accepts additional fields of type Object.*

## Structure

`InstallmentPlanUpdateResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RefOrderNumber` | `String` | Optional | - | String getRefOrderNumber() | setRefOrderNumber(String refOrderNumber) |
| `InstallmentPlanNumber` | `String` | Optional | - | String getInstallmentPlanNumber() | setInstallmentPlanNumber(String installmentPlanNumber) |
| `Status` | [`PlanStatus`](../../doc/models/plan-status.md) | Required | - | PlanStatus getStatus() | setStatus(PlanStatus status) |
| `ShippingStatus` | [`ShippingStatus`](../../doc/models/shipping-status.md) | Required | - | ShippingStatus getShippingStatus() | setShippingStatus(ShippingStatus shippingStatus) |
| `NewAmount` | `Double` | Optional | - | Double getNewAmount() | setNewAmount(Double newAmount) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.InstallmentPlanUpdateResponse;
import com.splitit.sandbox.webapiv3.models.PlanStatus;
import com.splitit.sandbox.webapiv3.models.ShippingStatus;
import java.io.IOException;

InstallmentPlanUpdateResponse installmentPlanUpdateResponse = new InstallmentPlanUpdateResponse.Builder(
    PlanStatus.CLEARED,
    ShippingStatus.DELIVERED
)
.refOrderNumber("RefOrderNumber4")
.installmentPlanNumber("InstallmentPlanNumber4")
.newAmount(202.06D)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

