
# Token Details

*This model accepts additional fields of type Any.*

## Structure

`TokenDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `symbol` | `str` | Required | Token symbol identifier |
| `lanes` | `Dict[str, Any]` | Required | Available token lanes: source chain to array of destination chains |
| `chains` | [`List[TokenChainInfo]`](../../doc/models/token-chain-info.md) | Required | Detailed information about the token on each chain |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from ccipdirectoryandconfigurationrestapiv1.models.pool_type import PoolType
from ccipdirectoryandconfigurationrestapiv1.models.token_chain_info import TokenChainInfo
from ccipdirectoryandconfigurationrestapiv1.models.token_details import TokenDetails

token_details = TokenDetails(
    symbol='symbol0',
    lanes={
        'key0': jsonpickle.decode('{"key1":"val1","key2":"val2"}'),
        'key1': jsonpickle.decode('{"key1":"val1","key2":"val2"}'),
        'key2': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    },
    chains=[
        TokenChainInfo(
            chain_id=246,
            chain_name='chainName0',
            token_address='tokenAddress0',
            decimals=18,
            pool_type=PoolType.LOCKRELEASE,
            pool_address='poolAddress8',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    ],
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

