
# Chain Config Error

*This model accepts additional fields of type Any.*

## Structure

`ChainConfigError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chain_id` | `int` | Required | Chain ID of the failed configuration |
| `network_id` | `str` | Required | Network identifier of the failed configuration |
| `reason` | `str` | Required | Reason for the configuration failure |
| `missing_fields` | `List[str]` | Required | List of missing required fields |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from ccipdirectoryandconfigurationrestapiv1.models.chain_config_error import ChainConfigError

chain_config_error = ChainConfigError(
    chain_id=146,
    network_id='networkId6',
    reason='reason6',
    missing_fields=[
        'missingFields1',
        'missingFields2'
    ],
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

