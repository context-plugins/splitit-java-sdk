
# Installment Plan Update Request by Identifier

*This model accepts additional fields of type Object.*

## Structure

`InstallmentPlanUpdateRequestByIdentifier`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RefOrderNumber` | `String` | Optional | - | String getRefOrderNumber() | setRefOrderNumber(String refOrderNumber) |
| `TrackingNumber` | `String` | Optional | - | String getTrackingNumber() | setTrackingNumber(String trackingNumber) |
| `Capture` | `Boolean` | Optional | - | Boolean getCapture() | setCapture(Boolean capture) |
| `ShippingStatus` | [`ShippingStatus`](../../doc/models/shipping-status.md) | Optional | - | ShippingStatus getShippingStatus() | setShippingStatus(ShippingStatus shippingStatus) |
| `NewAmount` | `Double` | Optional | - | Double getNewAmount() | setNewAmount(Double newAmount) |
| `Identifier` | [`IdentifierContract`](../../doc/models/identifier-contract.md) | Optional | - | IdentifierContract getIdentifier() | setIdentifier(IdentifierContract identifier) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.InstallmentPlanUpdateRequestByIdentifier;
import com.splitit.sandbox.webapiv3.models.ShippingStatus;
import java.io.IOException;

InstallmentPlanUpdateRequestByIdentifier installmentPlanUpdateRequestByIdentifier = new InstallmentPlanUpdateRequestByIdentifier.Builder()
    .refOrderNumber("RefOrderNumber4")
    .trackingNumber("TrackingNumber4")
    .capture(false)
    .shippingStatus(ShippingStatus.PENDING)
    .newAmount(22.56D)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

