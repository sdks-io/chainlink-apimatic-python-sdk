
# Token Chain Data

*This model accepts additional fields of type Any.*

## Structure

`TokenChainData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chain_id` | int \| str | Required | This is a container for one-of cases. |
| `chain_name` | `str` | Required | Human-readable name of the chain |
| `token_address` | `str` | Required | Token contract address on this chain |
| `decimals` | `int` | Required | Number of decimals used for the token<br><br>**Constraints**: `>= 0`, `<= 18` |
| `pool_type` | [`PoolType`](../../doc/models/pool-type.md) | Required | Type of pool for this token |
| `pool_address` | `str` | Required | Token pool contract address (if applicable) |
| `name` | `str` | Optional | Name of the token |
| `symbol` | `str` | Optional | Symbol of the token |
| `destinations` | `List[str]` | Optional | Destination chains this token can be sent to |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from ccipdirectoryandconfigurationrestapiv1.models.pool_type import PoolType
from ccipdirectoryandconfigurationrestapiv1.models.token_chain_data import TokenChainData

token_chain_data = TokenChainData(
    chain_id=38,
    chain_name='chainName2',
    token_address='tokenAddress8',
    decimals=18,
    pool_type=PoolType.LOCKRELEASE,
    pool_address='poolAddress0',
    name='name8',
    symbol='symbol0',
    destinations=[
        'destinations8',
        'destinations9'
    ],
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

