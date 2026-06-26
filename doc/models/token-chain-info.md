
# Token Chain Info

*This model accepts additional fields of type Any.*

## Structure

`TokenChainInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chain_id` | int \| str | Required | This is a container for one-of cases. |
| `chain_name` | `str` | Required | Human-readable name of the chain |
| `token_address` | `str` | Required | Token contract address on this chain |
| `decimals` | `int` | Required | Number of decimals used for the token<br><br>**Constraints**: `>= 0`, `<= 18` |
| `pool_type` | [`PoolType`](../../doc/models/pool-type.md) | Required | Type of pool for this token |
| `pool_address` | `str` | Required | Token pool contract address (if applicable) |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from ccipdirectoryandconfigurationrestapiv1.models.pool_type import PoolType
from ccipdirectoryandconfigurationrestapiv1.models.token_chain_info import TokenChainInfo

token_chain_info = TokenChainInfo(
    chain_id=244,
    chain_name='chainName0',
    token_address='tokenAddress0',
    decimals=18,
    pool_type=PoolType.USDC,
    pool_address='poolAddress8',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

