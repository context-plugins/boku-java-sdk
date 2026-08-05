
# Refund Status

Status of the refund at the time this response was returned.

If 'in-progress' is returned, the refund call should be re-issued with the same request ID until a final status is reached.
If null, no refund was created, e.g. because the request was rejected.

## Enumeration

`RefundStatus`

## Fields

| Name |
|  --- |
| `SUCCESS` |
| `FAILED` |
| `INPROGRESS` |

## Example

```java
import com.boku.gbapi4stage.models.RefundStatus;

RefundStatus refundStatus = RefundStatus.FAILED;
```

