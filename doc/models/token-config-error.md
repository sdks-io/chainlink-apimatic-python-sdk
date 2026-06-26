
# Token Config Error

*This model accepts additional fields of type Any.*

## Structure

`TokenConfigError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `symbol` | `str` | Required | Token symbol |
| `reason` | `str` | Required | Reason for the configuration error |
| `missing_fields` | `List[str]` | Required | List of missing required fields |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from ccipdirectoryandconfigurationrestapiv1.models.token_config_error import TokenConfigError

token_config_error = TokenConfigError(
    symbol='symbol6',
    reason='reason2',
    missing_fields=[
        'missingFields3'
    ],
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

