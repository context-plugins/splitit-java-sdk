
# Installment Plan Refund Response

*This model accepts additional fields of type Object.*

## Structure

`InstallmentPlanRefundResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RefundId` | `String` | Optional | - | String getRefundId() | setRefundId(String refundId) |
| `InstallmentPlanNumber` | `String` | Optional | - | String getInstallmentPlanNumber() | setInstallmentPlanNumber(String installmentPlanNumber) |
| `Currency` | `String` | Optional | - | String getCurrency() | setCurrency(String currency) |
| `NonCreditRefundAmount` | `Double` | Optional | - | Double getNonCreditRefundAmount() | setNonCreditRefundAmount(Double nonCreditRefundAmount) |
| `CreditRefundAmount` | `Double` | Optional | - | Double getCreditRefundAmount() | setCreditRefundAmount(Double creditRefundAmount) |
| `Summary` | [`RefundSummary`](../../doc/models/refund-summary.md) | Optional | - | RefundSummary getSummary() | setSummary(RefundSummary summary) |
| `ReferenceId` | `String` | Optional | - | String getReferenceId() | setReferenceId(String referenceId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.InstallmentPlanRefundResponse;
import java.io.IOException;

InstallmentPlanRefundResponse installmentPlanRefundResponse = new InstallmentPlanRefundResponse.Builder()
    .refundId("RefundId2")
    .installmentPlanNumber("InstallmentPlanNumber6")
    .currency("Currency0")
    .nonCreditRefundAmount(144.56D)
    .creditRefundAmount(186.9D)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

