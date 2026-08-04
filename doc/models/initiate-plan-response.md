
# Initiate Plan Response

*This model accepts additional fields of type Object.*

## Structure

`InitiatePlanResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `InstallmentPlanNumber` | `String` | Optional | - | String getInstallmentPlanNumber() | setInstallmentPlanNumber(String installmentPlanNumber) |
| `RefOrderNumber` | `String` | Optional | - | String getRefOrderNumber() | setRefOrderNumber(String refOrderNumber) |
| `PurchaseMethod` | [`PurchaseMethod`](../../doc/models/purchase-method.md) | Optional | - | PurchaseMethod getPurchaseMethod() | setPurchaseMethod(PurchaseMethod purchaseMethod) |
| `Status` | [`PlanStatus`](../../doc/models/plan-status.md) | Required | - | PlanStatus getStatus() | setStatus(PlanStatus status) |
| `Currency` | `String` | Optional | - | String getCurrency() | setCurrency(String currency) |
| `Amount` | `Double` | Optional | - | Double getAmount() | setAmount(Double amount) |
| `ExtendedParams` | `Map<String, String>` | Optional | - | Map<String, String> getExtendedParams() | setExtendedParams(Map<String, String> extendedParams) |
| `Shopper` | [`ShopperData`](../../doc/models/shopper-data.md) | Optional | - | ShopperData getShopper() | setShopper(ShopperData shopper) |
| `BillingAddress` | [`AddressData`](../../doc/models/address-data.md) | Optional | - | AddressData getBillingAddress() | setBillingAddress(AddressData billingAddress) |
| `CheckoutUrl` | `String` | Optional | - | String getCheckoutUrl() | setCheckoutUrl(String checkoutUrl) |
| `PrincipalAmount` | `Double` | Optional | - | Double getPrincipalAmount() | setPrincipalAmount(Double principalAmount) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.models.InitiatePlanResponse;
import com.splitit.sandbox.webapiv3.models.PlanStatus;
import com.splitit.sandbox.webapiv3.models.PurchaseMethod;
import java.io.IOException;

InitiatePlanResponse initiatePlanResponse = new InitiatePlanResponse.Builder(
    PlanStatus.CLEARED
)
.installmentPlanNumber("InstallmentPlanNumber4")
.refOrderNumber("RefOrderNumber4")
.purchaseMethod(PurchaseMethod.INSTORE)
.currency("Currency8")
.amount(203.12D)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

