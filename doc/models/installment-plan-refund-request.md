
# Installment Plan Refund Request

*This model accepts additional fields of type Object.*

## Structure

`InstallmentPlanRefundRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Amount` | `double` | Required | - | double getAmount() | setAmount(double amount) |
| `RefundStrategy` | [`RefundStrategy`](../../doc/models/refund-strategy.md) | Optional | - | RefundStrategy getRefundStrategy() | setRefundStrategy(RefundStrategy refundStrategy) |
| `ReferenceId` | `String` | Optional | - | String getReferenceId() | setReferenceId(String referenceId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.InstallmentPlanRefundRequest;
import com.splitit.sandbox.webapiv3.models.RefundStrategy;
import java.io.IOException;

InstallmentPlanRefundRequest installmentPlanRefundRequest = new InstallmentPlanRefundRequest.Builder(
    37.12D
)
.refundStrategy(RefundStrategy.FUTUREINSTALLMENTSFIRST)
.referenceId("ReferenceId8")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

