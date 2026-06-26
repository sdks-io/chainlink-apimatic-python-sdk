
# Token Metadata

*This model accepts additional fields of type Any.*

## Structure

`TokenMetadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `environment` | [`Environment`](../../doc/models/environment.md) | Required | The network environment |
| `timestamp` | `datetime` | Required | ISO timestamp of the response |
| `request_id` | `uuid\|str` | Required | Unique identifier for the request |
| `ignored_token_count` | `int` | Required | Number of tokens ignored due to configuration issues<br><br>**Constraints**: `>= 0` |
| `valid_token_count` | `int` | Required | Number of valid tokens in the response<br><br>**Constraints**: `>= 0` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from ccipdirectoryandconfigurationrestapiv1.models.environment import Environment
from ccipdirectoryandconfigurationrestapiv1.models.token_metadata import TokenMetadata

token_metadata = TokenMetadata(
    environment=Environment.MAINNET,
    timestamp=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    request_id='00000adc-0000-0000-0000-000000000000',
    ignored_token_count=172,
    valid_token_count=248,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

