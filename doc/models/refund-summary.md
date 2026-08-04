
# Refund Summary

*This model accepts additional fields of type Object.*

## Structure

`RefundSummary`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TotalAmount` | `Double` | Optional | - | Double getTotalAmount() | setTotalAmount(Double totalAmount) |
| `FailedAmount` | `Double` | Optional | - | Double getFailedAmount() | setFailedAmount(Double failedAmount) |
| `SucceededAmount` | `Double` | Optional | - | Double getSucceededAmount() | setSucceededAmount(Double succeededAmount) |
| `PendingAmount` | `Double` | Optional | - | Double getPendingAmount() | setPendingAmount(Double pendingAmount) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.RefundSummary;
import java.io.IOException;

RefundSummary refundSummary = new RefundSummary.Builder()
    .totalAmount(23.44D)
    .failedAmount(52.62D)
    .succeededAmount(151.58D)
    .pendingAmount(137.38D)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

