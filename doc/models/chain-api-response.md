
# Chain Api Response

*This model accepts additional fields of type Any.*

## Structure

`ChainApiResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata` | [`ChainMetadata`](../../doc/models/chain-metadata.md) | Required | - |
| `data` | [`Data`](../../doc/models/data.md) | Required | Chain details grouped by chain family |
| `ignored` | [`List[ChainConfigError]`](../../doc/models/chain-config-error.md) | Required | List of chains that could not be configured |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from ccipdirectoryandconfigurationrestapiv1.models.chain_api_response import ChainApiResponse
from ccipdirectoryandconfigurationrestapiv1.models.chain_config_error import ChainConfigError
from ccipdirectoryandconfigurationrestapiv1.models.chain_details import ChainDetails
from ccipdirectoryandconfigurationrestapiv1.models.chain_family import ChainFamily
from ccipdirectoryandconfigurationrestapiv1.models.chain_metadata import ChainMetadata
from ccipdirectoryandconfigurationrestapiv1.models.chain_type import ChainType
from ccipdirectoryandconfigurationrestapiv1.models.data import Data
from ccipdirectoryandconfigurationrestapiv1.models.environment import Environment
from ccipdirectoryandconfigurationrestapiv1.models.search_type import SearchType

chain_api_response = ChainApiResponse(
    metadata=ChainMetadata(
        environment=Environment.MAINNET,
        timestamp=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
        request_id='000009f4-0000-0000-0000-000000000000',
        ignored_chain_count=134,
        valid_chain_count=148,
        search_query='searchQuery4',
        search_type=SearchType.SELECTOR,
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    data=Data(
        evm={
            'key0': ChainDetails(
                chain_id=136,
                display_name='displayName2',
                selector='selector6',
                internal_id='internalId8',
                fee_tokens=[
                    'String4',
                    'String5'
                ],
                router='router4',
                rmn='rmn0',
                chain_type=ChainType.SUI,
                chain_family=ChainFamily.CANTON,
                supported=False,
                registry_module='registryModule8',
                token_admin_registry='tokenAdminRegistry0',
                token_pool_factory='tokenPoolFactory8',
                fee_quoter='feeQuoter2',
                mcms='mcms8',
                additional_properties={
                    'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                }
            )
        },
        solana={
            'key0': ChainDetails(
                chain_id=10,
                display_name='displayName8',
                selector='selector6',
                internal_id='internalId8',
                fee_tokens=[
                    'String4',
                    'String5'
                ],
                router='router4',
                rmn='rmn0',
                chain_type=ChainType.TRON,
                chain_family=ChainFamily.CANTON,
                supported=False,
                registry_module='registryModule2',
                token_admin_registry='tokenAdminRegistry0',
                token_pool_factory='tokenPoolFactory8',
                fee_quoter='feeQuoter2',
                mcms='mcms8',
                additional_properties={
                    'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                }
            ),
            'key1': ChainDetails(
                chain_id=10,
                display_name='displayName8',
                selector='selector6',
                internal_id='internalId8',
                fee_tokens=[
                    'String4',
                    'String5'
                ],
                router='router4',
                rmn='rmn0',
                chain_type=ChainType.TRON,
                chain_family=ChainFamily.CANTON,
                supported=False,
                registry_module='registryModule2',
                token_admin_registry='tokenAdminRegistry0',
                token_pool_factory='tokenPoolFactory8',
                fee_quoter='feeQuoter2',
                mcms='mcms8',
                additional_properties={
                    'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                }
            ),
            'key2': ChainDetails(
                chain_id=10,
                display_name='displayName8',
                selector='selector6',
                internal_id='internalId8',
                fee_tokens=[
                    'String4',
                    'String5'
                ],
                router='router4',
                rmn='rmn0',
                chain_type=ChainType.TRON,
                chain_family=ChainFamily.CANTON,
                supported=False,
                registry_module='registryModule2',
                token_admin_registry='tokenAdminRegistry0',
                token_pool_factory='tokenPoolFactory8',
                fee_quoter='feeQuoter2',
                mcms='mcms8',
                additional_properties={
                    'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                }
            )
        },
        aptos={
            'key0': ChainDetails(
                chain_id=64,
                display_name='displayName6',
                selector='selector8',
                internal_id='internalId0',
                fee_tokens=[
                    'String2',
                    'String3',
                    'String4'
                ],
                router='router6',
                rmn='rmn8',
                chain_type=ChainType.SOLANA,
                chain_family=ChainFamily.SOLANA,
                supported=False,
                registry_module='registryModule0',
                token_admin_registry='tokenAdminRegistry2',
                token_pool_factory='tokenPoolFactory0',
                fee_quoter='feeQuoter4',
                mcms='mcms0',
                additional_properties={
                    'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                }
            ),
            'key1': ChainDetails(
                chain_id=64,
                display_name='displayName6',
                selector='selector8',
                internal_id='internalId0',
                fee_tokens=[
                    'String2',
                    'String3',
                    'String4'
                ],
                router='router6',
                rmn='rmn8',
                chain_type=ChainType.SOLANA,
                chain_family=ChainFamily.SOLANA,
                supported=False,
                registry_module='registryModule0',
                token_admin_registry='tokenAdminRegistry2',
                token_pool_factory='tokenPoolFactory0',
                fee_quoter='feeQuoter4',
                mcms='mcms0',
                additional_properties={
                    'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                }
            )
        },
        sui={
            'key0': ChainDetails(
                chain_id=216,
                display_name='displayName4',
                selector='selector0',
                internal_id='internalId2',
                fee_tokens=[
                    'String0',
                    'String1'
                ],
                router='router8',
                rmn='rmn6',
                chain_type=ChainType.TRON,
                chain_family=ChainFamily.CANTON,
                supported=False,
                registry_module='registryModule8',
                token_admin_registry='tokenAdminRegistry4',
                token_pool_factory='tokenPoolFactory2',
                fee_quoter='feeQuoter6',
                mcms='mcms2',
                additional_properties={
                    'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                }
            )
        },
        tron={
            'key0': ChainDetails(
                chain_id=140,
                display_name='displayName2',
                selector='selector2',
                internal_id='internalId4',
                fee_tokens=[
                    'String8',
                    'String9'
                ],
                router='router0',
                rmn='rmn6',
                chain_type=ChainType.TRON,
                chain_family=ChainFamily.STARKNET,
                supported=False,
                registry_module='registryModule6',
                token_admin_registry='tokenAdminRegistry6',
                token_pool_factory='tokenPoolFactory4',
                fee_quoter='feeQuoter8',
                mcms='mcms4',
                additional_properties={
                    'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                }
            )
        },
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    ignored=[
        ChainConfigError(
            chain_id=192,
            network_id='networkId6',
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

