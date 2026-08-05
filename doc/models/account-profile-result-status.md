
# Account Profile Result Status

The status of the operation

## Enumeration

`AccountProfileResultStatus`

## Fields

| Name | Description |
|  --- | --- |
| `OK` | The account profile was retrieved successfully |
| `NOTFOUND` | The record identified corresponds to an account whose identity has not yet been confirmed, or has not yet agreed to have profile information queried. |
| `NOTAUTHORIZED` | The account profile was retrieved successfully |
| `ERROR` | An unspecified error occurred while fetching profile information for this record |

## Example

```java
import com.boku.gbapi4stage.models.AccountProfileResultStatus;

AccountProfileResultStatus accountProfileResultStatus = AccountProfileResultStatus.OK;
```

