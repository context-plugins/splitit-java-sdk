
# Installment Plan Create Response

*This model accepts additional fields of type Object.*

## Structure

`InstallmentPlanCreateResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `InstallmentPlanNumber` | `String` | Optional | - | String getInstallmentPlanNumber() | setInstallmentPlanNumber(String installmentPlanNumber) |
| `DateCreated` | `LocalDateTime` | Required | - | LocalDateTime getDateCreated() | setDateCreated(LocalDateTime dateCreated) |
| `RefOrderNumber` | `String` | Optional | - | String getRefOrderNumber() | setRefOrderNumber(String refOrderNumber) |
| `PurchaseMethod` | [`PurchaseMethod`](../../doc/models/purchase-method.md) | Optional | - | PurchaseMethod getPurchaseMethod() | setPurchaseMethod(PurchaseMethod purchaseMethod) |
| `Status` | [`PlanStatus`](../../doc/models/plan-status.md) | Required | - | PlanStatus getStatus() | setStatus(PlanStatus status) |
| `Currency` | `String` | Optional | - | String getCurrency() | setCurrency(String currency) |
| `OriginalAmount` | `Double` | Optional | - | Double getOriginalAmount() | setOriginalAmount(Double originalAmount) |
| `Amount` | `Double` | Optional | - | Double getAmount() | setAmount(Double amount) |
| `ExtendedParams` | `Map<String, String>` | Optional | - | Map<String, String> getExtendedParams() | setExtendedParams(Map<String, String> extendedParams) |
| `Authorization` | [`AuthorizationModel`](../../doc/models/authorization-model.md) | Optional | - | AuthorizationModel getAuthorization() | setAuthorization(AuthorizationModel authorization) |
| `Shopper` | [`ShopperData`](../../doc/models/shopper-data.md) | Optional | - | ShopperData getShopper() | setShopper(ShopperData shopper) |
| `BillingAddress` | [`AddressData`](../../doc/models/address-data.md) | Optional | - | AddressData getBillingAddress() | setBillingAddress(AddressData billingAddress) |
| `PaymentMethod` | [`PaymentMethodModel`](../../doc/models/payment-method-model.md) | Optional | - | PaymentMethodModel getPaymentMethod() | setPaymentMethod(PaymentMethodModel paymentMethod) |
| `Installments` | [`List<Installment>`](../../doc/models/installment.md) | Optional | - | List<Installment> getInstallments() | setInstallments(List<Installment> installments) |
| `Links` | [`LinksData`](../../doc/models/links-data.md) | Optional | - | LinksData getLinks() | setLinks(LinksData links) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import com.splitit.sandbox.webapiv3.ApiHelper;
import com.splitit.sandbox.webapiv3.DateTimeHelper;
import com.splitit.sandbox.webapiv3.models.InstallmentPlanCreateResponse;
import com.splitit.sandbox.webapiv3.models.PlanStatus;
import com.splitit.sandbox.webapiv3.models.PurchaseMethod;
import java.io.IOException;

InstallmentPlanCreateResponse installmentPlanCreateResponse = new InstallmentPlanCreateResponse.Builder(
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
    PlanStatus.ACTIVE
)
.installmentPlanNumber("InstallmentPlanNumber8")
.refOrderNumber("RefOrderNumber8")
.purchaseMethod(PurchaseMethod.ECOMMERCE)
.currency("Currency2")
.originalAmount(91.96D)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

