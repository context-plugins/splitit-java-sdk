
# Plan Data Model

*This model accepts additional fields of type Object.*

## Structure

`PlanDataModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TotalAmount` | `double` | Required | - | double getTotalAmount() | setTotalAmount(double totalAmount) |
| `Currency` | `String` | Optional | - | String getCurrency() | setCurrency(String currency) |
| `NumberOfInstallments` | `Integer` | Optional | - | Integer getNumberOfInstallments() | setNumberOfInstallments(Integer numberOfInstallments) |
| `TerminalId` | `String` | Optional | - | String getTerminalId() | setTerminalId(String terminalId) |
| `PurchaseMethod` | [`PurchaseMethod`](../../doc/models/purchase-method.md) | Required | - | PurchaseMethod getPurchaseMethod() | setPurchaseMethod(PurchaseMethod purchaseMethod) |
| `RefOrderNumber` | `String` | Optional | - | String getRefOrderNumber() | setRefOrderNumber(String refOrderNumber) |
| `ExtendedParams` | `Map<String, String>` | Optional | - | Map<String, String> getExtendedParams() | setExtendedParams(Map<String, String> extendedParams) |
| `FirstInstallmentAmount` | `Double` | Optional | - | Double getFirstInstallmentAmount() | setFirstInstallmentAmount(Double firstInstallmentAmount) |
| `FirstInstallmentDate` | `LocalDateTime` | Optional | - | LocalDateTime getFirstInstallmentDate() | setFirstInstallmentDate(LocalDateTime firstInstallmentDate) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.PlanDataModel;
import com.splitit.sandbox.webapiv3.models.PurchaseMethod;
import java.io.IOException;
import java.util.LinkedHashMap;

PlanDataModel planDataModel = new PlanDataModel.Builder(
    114.28D,
    PurchaseMethod.PHONEORDER
)
.currency("Currency2")
.numberOfInstallments(26)
.terminalId("TerminalId2")
.refOrderNumber("RefOrderNumber8")
.extendedParams(new LinkedHashMap<String, String>() {{
        put("key0", "ExtendedParams2");
        put("key1", "ExtendedParams1");
    }})
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

