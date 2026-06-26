
# On Ramp

*This model accepts additional fields of type Any.*

## Structure

`OnRamp`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `address` | `str` | Required | OnRamp contract address |
| `version` | `str` | Required | Normalized semantic version of the OnRamp contract<br><br>**Constraints**: *Pattern*: `^\d+\.\d+\.\d+$` |
| `enforce_out_of_order` | `bool` | Optional | Whether the OnRamp enforces out-of-order execution |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from ccipdirectoryandconfigurationrestapiv1.models.on_ramp import OnRamp

on_ramp = OnRamp(
    address='address4',
    version='version4',
    enforce_out_of_order=False,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

