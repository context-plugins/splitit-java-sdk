
# Plan Data

*This model accepts additional fields of type Object.*

## Structure

`PlanData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TerminalId` | `String` | Optional | - | String getTerminalId() | setTerminalId(String terminalId) |
| `TotalAmount` | `double` | Required | - | double getTotalAmount() | setTotalAmount(double totalAmount) |
| `FirstInstallmentAmount` | `Double` | Optional | - | Double getFirstInstallmentAmount() | setFirstInstallmentAmount(Double firstInstallmentAmount) |
| `Currency` | `String` | Optional | - | String getCurrency() | setCurrency(String currency) |
| `NumberOfInstallments` | `int` | Required | - | int getNumberOfInstallments() | setNumberOfInstallments(int numberOfInstallments) |
| `PurchaseMethod` | [`PurchaseMethod`](../../doc/models/purchase-method.md) | Required | - | PurchaseMethod getPurchaseMethod() | setPurchaseMethod(PurchaseMethod purchaseMethod) |
| `RefOrderNumber` | `String` | Optional | - | String getRefOrderNumber() | setRefOrderNumber(String refOrderNumber) |
| `AllowedInstallmentOptions` | `List<Integer>` | Optional | - | List<Integer> getAllowedInstallmentOptions() | setAllowedInstallmentOptions(List<Integer> allowedInstallmentOptions) |
| `Tags` | `Map<String, String>` | Optional | - | Map<String, String> getTags() | setTags(Map<String, String> tags) |
| `ProcessingData` | [`ProcessingData`](../../doc/models/processing-data.md) | Optional | - | ProcessingData getProcessingData() | setProcessingData(ProcessingData processingData) |
| `FirstInstallmentDate` | `LocalDateTime` | Optional | - | LocalDateTime getFirstInstallmentDate() | setFirstInstallmentDate(LocalDateTime firstInstallmentDate) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.PlanData;
import com.splitit.sandbox.webapiv3.models.PurchaseMethod;
import java.io.IOException;
import java.util.Arrays;

PlanData planData = new PlanData.Builder(
    171.52D,
    66,
    PurchaseMethod.PHONEORDER
)
.terminalId("TerminalId6")
.firstInstallmentAmount(73.36D)
.currency("Currency8")
.refOrderNumber("RefOrderNumber4")
.allowedInstallmentOptions(Arrays.asList(
        238,
        239
    ))
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

