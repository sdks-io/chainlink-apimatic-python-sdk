
# Lane Config Error

*This model accepts additional fields of type Any.*

## Structure

`LaneConfigError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `source_chain` | `str` | Required | Source chain identifier that failed configuration |
| `destination_chain` | `str` | Required | Destination chain identifier that failed configuration |
| `reason` | `str` | Required | Human-readable reason for the configuration failure |
| `missing_fields` | `List[str]` | Required | List of missing or invalid configuration fields |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from ccipdirectoryandconfigurationrestapiv1.models.lane_config_error import LaneConfigError

lane_config_error = LaneConfigError(
    source_chain='sourceChain0',
    destination_chain='destinationChain0',
    reason='reason0',
    missing_fields=[
        'missingFields5'
    ],
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

