
# Charge Status

Status of the charge at the time this response was returned.

If 'in-progress' is returned, the charge call should be re-issued with the same request ID until a final status is reached.
If null, no charge was created (e.g., because the request was rejected).

## Enumeration

`ChargeStatus`

## Fields

| Name |
|  --- |
| `SUCCESS` |
| `FAILED` |
| `INPROGRESS` |

## Example

```java
import com.boku.gbapi4stage.models.ChargeStatus;

ChargeStatus chargeStatus = ChargeStatus.INPROGRESS;
```

