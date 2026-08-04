
# Installment Plan Update Request

*This model accepts additional fields of type Object.*

## Structure

`InstallmentPlanUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RefOrderNumber` | `String` | Optional | - | String getRefOrderNumber() | setRefOrderNumber(String refOrderNumber) |
| `TrackingNumber` | `String` | Optional | - | String getTrackingNumber() | setTrackingNumber(String trackingNumber) |
| `Capture` | `Boolean` | Optional | - | Boolean getCapture() | setCapture(Boolean capture) |
| `ShippingStatus` | [`ShippingStatus`](../../doc/models/shipping-status.md) | Optional | - | ShippingStatus getShippingStatus() | setShippingStatus(ShippingStatus shippingStatus) |
| `NewAmount` | `Double` | Optional | - | Double getNewAmount() | setNewAmount(Double newAmount) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.InstallmentPlanUpdateRequest;
import com.splitit.sandbox.webapiv3.models.ShippingStatus;
import java.io.IOException;

InstallmentPlanUpdateRequest installmentPlanUpdateRequest = new InstallmentPlanUpdateRequest.Builder()
    .refOrderNumber("RefOrderNumber8")
    .trackingNumber("TrackingNumber0")
    .capture(false)
    .shippingStatus(ShippingStatus.SHIPPED)
    .newAmount(220D)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

