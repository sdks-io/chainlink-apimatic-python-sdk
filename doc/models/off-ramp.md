
# Off Ramp

*This model accepts additional fields of type Any.*

## Structure

`OffRamp`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `address` | `str` | Required | OffRamp contract address |
| `version` | `str` | Required | Normalized semantic version of the OffRamp contract<br><br>**Constraints**: *Pattern*: `^\d+\.\d+\.\d+$` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from ccipdirectoryandconfigurationrestapiv1.models.off_ramp import OffRamp

off_ramp = OffRamp(
    address='address4',
    version='version4',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

