
# Lane Metadata

*This model accepts additional fields of type Any.*

## Structure

`LaneMetadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `environment` | [`Environment`](../../doc/models/environment.md) | Required | The network environment |
| `timestamp` | `datetime` | Required | ISO timestamp of the response |
| `request_id` | `uuid\|str` | Required | Unique identifier for the request |
| `ignored_lane_count` | `int` | Required | Number of lanes ignored due to configuration issues<br><br>**Constraints**: `>= 0` |
| `valid_lane_count` | `int` | Required | Number of valid lanes in the response<br><br>**Constraints**: `>= 0` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from ccipdirectoryandconfigurationrestapiv1.models.environment import Environment
from ccipdirectoryandconfigurationrestapiv1.models.lane_metadata import LaneMetadata

lane_metadata = LaneMetadata(
    environment=Environment.MAINNET,
    timestamp=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    request_id='0000015c-0000-0000-0000-000000000000',
    ignored_lane_count=210,
    valid_lane_count=180,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

