
# Chain Metadata

*This model accepts additional fields of type Any.*

## Structure

`ChainMetadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `environment` | [`Environment`](../../doc/models/environment.md) | Required | The network environment |
| `timestamp` | `datetime` | Required | ISO timestamp of the response |
| `request_id` | `uuid\|str` | Required | Unique identifier for the request |
| `ignored_chain_count` | `int` | Required | Number of chains ignored due to configuration issues<br><br>**Constraints**: `>= 0` |
| `valid_chain_count` | `int` | Required | Number of valid chains in the response<br><br>**Constraints**: `>= 0` |
| `search_query` | `str` | Optional | The search query that was used (only present when search parameter was provided) |
| `search_type` | [`SearchType`](../../doc/models/search-type.md) | Optional | The detected type of search query. 'selector' for CCIP selectors (>17 digits), 'chainId' for chain IDs (≤17 digits or Solana base58), 'internalId' for kebab-case identifiers, 'displayName' for fuzzy text search. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from ccipdirectoryandconfigurationrestapiv1.models.chain_metadata import ChainMetadata
from ccipdirectoryandconfigurationrestapiv1.models.environment import Environment
from ccipdirectoryandconfigurationrestapiv1.models.search_type import SearchType

chain_metadata = ChainMetadata(
    environment=Environment.MAINNET,
    timestamp=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    request_id='00000ec6-0000-0000-0000-000000000000',
    ignored_chain_count=8,
    valid_chain_count=234,
    search_query='searchQuery8',
    search_type=SearchType.INTERNALID,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

