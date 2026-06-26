
# Token Api Response

*This model accepts additional fields of type Any.*

## Structure

`TokenApiResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata` | [`TokenMetadata`](../../doc/models/token-metadata.md) | Required | - |
| `data` | [`Dict[str, TokenChainData]`](../../doc/models/token-chain-data.md) | Required | Token data indexed by token symbol and then by chain ID/selector |
| `ignored` | [`List[TokenConfigError]`](../../doc/models/token-config-error.md) | Required | List of tokens that were ignored due to configuration issues |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from ccipdirectoryandconfigurationrestapiv1.models.environment import Environment
from ccipdirectoryandconfigurationrestapiv1.models.pool_type import PoolType
from ccipdirectoryandconfigurationrestapiv1.models.token_api_response import TokenApiResponse
from ccipdirectoryandconfigurationrestapiv1.models.token_chain_data import TokenChainData
from ccipdirectoryandconfigurationrestapiv1.models.token_config_error import TokenConfigError
from ccipdirectoryandconfigurationrestapiv1.models.token_metadata import TokenMetadata

token_api_response = TokenApiResponse(
    metadata=TokenMetadata(
        environment=Environment.MAINNET,
        timestamp=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
        request_id='000009f4-0000-0000-0000-000000000000',
        ignored_token_count=212,
        valid_token_count=32,
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    data={
        'key0': TokenChainData(
            chain_id=242,
            chain_name='chainName4',
            token_address='tokenAddress4',
            decimals=16,
            pool_type=PoolType.LOCKRELEASE,
            pool_address='poolAddress2',
            name='name0',
            symbol='symbol2',
            destinations=[
                'destinations8'
            ],
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        ),
        'key1': TokenChainData(
            chain_id=242,
            chain_name='chainName4',
            token_address='tokenAddress4',
            decimals=16,
            pool_type=PoolType.LOCKRELEASE,
            pool_address='poolAddress2',
            name='name0',
            symbol='symbol2',
            destinations=[
                'destinations8'
            ],
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    },
    ignored=[
        TokenConfigError(
            symbol='symbol0',
            reason='reason6',
            missing_fields=[
                'missingFields9',
                'missingFields0'
            ],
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

