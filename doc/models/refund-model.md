
# Refund Model

*This model accepts additional fields of type Object.*

## Structure

`RefundModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RefundId` | `String` | Optional | - | String getRefundId() | setRefundId(String refundId) |
| `SubmitDate` | `LocalDateTime` | Required | - | LocalDateTime getSubmitDate() | setSubmitDate(LocalDateTime submitDate) |
| `TotalAmount` | `double` | Required | - | double getTotalAmount() | setTotalAmount(double totalAmount) |
| `Status` | [`RefundStatus`](../../doc/models/refund-status.md) | Required | - | RefundStatus getStatus() | setStatus(RefundStatus status) |
| `NonCreditRefundAmount` | `double` | Required | - | double getNonCreditRefundAmount() | setNonCreditRefundAmount(double nonCreditRefundAmount) |
| `CreditRefundAmount` | `double` | Required | - | double getCreditRefundAmount() | setCreditRefundAmount(double creditRefundAmount) |
| `ReferenceId` | `String` | Optional | - | String getReferenceId() | setReferenceId(String referenceId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.DateTimeHelper;
import com.splitit.sandbox.webapiv3.models.RefundModel;
import com.splitit.sandbox.webapiv3.models.RefundStatus;
import java.io.IOException;

RefundModel refundModel = new RefundModel.Builder(
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
    94.82D,
    RefundStatus.FAILED,
    38.66D,
    114.12D
)
.refundId("RefundId4")
.referenceId("ReferenceId2")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

