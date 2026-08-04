
# Plan Error Response Exception

*This model accepts additional fields of type Object.*

## Structure

`PlanErrorResponseException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TraceId` | `String` | Optional | - | String getTraceId() | setTraceId(String traceId) |
| `Error` | [`ErrorExtended`](../../doc/models/error-extended.md) | Optional | - | ErrorExtended getError() | setError(ErrorExtended error) |
| `InstallmentPlanNumber` | `String` | Optional | - | String getInstallmentPlanNumber() | setInstallmentPlanNumber(String installmentPlanNumber) |
| `PaymentInfo` | [`PaymentInfo`](../../doc/models/payment-info.md) | Optional | - | PaymentInfo getPaymentInfo() | setPaymentInfo(PaymentInfo paymentInfo) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
try {
    // make the API call
} catch (PlanErrorResponseException e) {
    e.printStackTrace();
} catch (ApiException e) {
    e.printStackTrace();
}
```

