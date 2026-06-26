
# Chain Info

Chain information used in lane endpoints. Note: chainType and chainFamily are intentionally excluded from this schema for API responses.

*This model accepts additional fields of type Any.*

## Structure

`ChainInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chain_id` | int \| str | Required | This is a container for one-of cases. |
| `display_name` | `str` | Required | Human-readable name of the chain |
| `selector` | `str` | Required | CCIP chain selector as a string |
| `internal_id` | `str` | Required | Internal identifier used in configuration |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from ccipdirectoryandconfigurationrestapiv1.models.chain_info import ChainInfo

chain_info = ChainInfo(
    chain_id=18,
    display_name='displayName8',
    selector='selector6',
    internal_id='internalId8',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

