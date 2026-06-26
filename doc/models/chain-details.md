
# Chain Details

*This model accepts additional fields of type Any.*

## Structure

`ChainDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chain_id` | int \| str | Required | This is a container for one-of cases. |
| `display_name` | `str` | Required | Human-readable name of the chain. For supported chains, this comes from configuration. For unsupported chains, it is derived from the internalId. |
| `selector` | `str` | Required | CCIP chain selector |
| `internal_id` | `str` | Required | Internal identifier for the chain |
| `fee_tokens` | List[str] \| List[[FeeTokenEnriched](../../doc/models/fee-token-enriched.md)] | Required | This is a container for one-of cases. |
| `router` | `str` | Required | CCIP Router contract address. Empty string for unsupported chains. |
| `rmn` | `str` | Required | Risk Management Network contract address. Empty string for unsupported chains. |
| `chain_type` | [`ChainType`](../../doc/models/chain-type.md) | Required | Type of blockchain |
| `chain_family` | [`ChainFamily`](../../doc/models/chain-family.md) | Required | Blockchain family grouping |
| `supported` | `bool` | Required | Whether this chain is fully supported with complete configuration. Unsupported chains have minimal details (empty router, rmn, feeTokens). |
| `registry_module` | `str` | Optional | Registry Module contract address (EVM chains only) |
| `token_admin_registry` | `str` | Optional | Token Admin Registry contract address (EVM and Aptos chains) |
| `token_pool_factory` | `str` | Optional | Token Pool Factory contract address (EVM chains only) |
| `fee_quoter` | `str` | Optional | Fee Quoter address (Solana chains only) |
| `mcms` | `str` | Optional | MCMS (Multi-Chain Management Service) address (Aptos chains only) |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from ccipdirectoryandconfigurationrestapiv1.models.chain_details import ChainDetails
from ccipdirectoryandconfigurationrestapiv1.models.chain_family import ChainFamily
from ccipdirectoryandconfigurationrestapiv1.models.chain_type import ChainType

chain_details = ChainDetails(
    chain_id=66,
    display_name='displayName8',
    selector='selector2',
    internal_id='internalId4',
    fee_tokens=[
        'String8'
    ],
    router='router0',
    rmn='rmn6',
    chain_type=ChainType.STARKNET,
    chain_family=ChainFamily.SOLANA,
    supported=False,
    registry_module='registryModule4',
    token_admin_registry='tokenAdminRegistry6',
    token_pool_factory='tokenPoolFactory4',
    fee_quoter='feeQuoter8',
    mcms='mcms4',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

