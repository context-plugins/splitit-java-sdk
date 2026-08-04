
# Installment

*This model accepts additional fields of type Object.*

## Structure

`Installment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `InstallmentNumber` | `int` | Required | - | int getInstallmentNumber() | setInstallmentNumber(int installmentNumber) |
| `Amount` | `double` | Required | - | double getAmount() | setAmount(double amount) |
| `ProcessDateTime` | `LocalDateTime` | Optional | - | LocalDateTime getProcessDateTime() | setProcessDateTime(LocalDateTime processDateTime) |
| `Status` | [`InstallmentStatus`](../../doc/models/installment-status.md) | Required | - | InstallmentStatus getStatus() | setStatus(InstallmentStatus status) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.DateTimeHelper;
import com.splitit.sandbox.webapiv3.models.Installment;
import com.splitit.sandbox.webapiv3.models.InstallmentStatus;
import java.io.IOException;

Installment installment = new Installment.Builder(
    82,
    251.2D,
    InstallmentStatus.CANCELED
)
.processDateTime(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

