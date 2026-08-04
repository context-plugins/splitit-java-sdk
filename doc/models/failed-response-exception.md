
# Failed Response Exception

*This model accepts additional fields of type Object.*

## Structure

`FailedResponseException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TraceId` | `String` | Optional | - | String getTraceId() | setTraceId(String traceId) |
| `Error` | [`ErrorExtended`](../../doc/models/error-extended.md) | Optional | - | ErrorExtended getError() | setError(ErrorExtended error) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
try {
    // make the API call
} catch (FailedResponseException e) {
    e.printStackTrace();
} catch (ApiException e) {
    e.printStackTrace();
}
```

