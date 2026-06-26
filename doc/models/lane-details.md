
# Lane Details

*This model accepts additional fields of type Any.*

## Structure

`LaneDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `source_chain` | [`ChainInfo`](../../doc/models/chain-info.md) | Required | Chain information used in lane endpoints. Note: chainType and chainFamily are intentionally excluded from this schema for API responses. |
| `destination_chain` | [`ChainInfo`](../../doc/models/chain-info.md) | Required | Chain information used in lane endpoints. Note: chainType and chainFamily are intentionally excluded from this schema for API responses. |
| `on_ramp` | [`OnRamp`](../../doc/models/on-ramp.md) | Required | - |
| `off_ramp` | [`OffRamp`](../../doc/models/off-ramp.md) | Required | - |
| `supported_tokens` | `List[str]` | Required | List of supported token keys (e.g., LINK, CCIP-BnM, USDC) |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from ccipdirectoryandconfigurationrestapiv1.models.chain_info import ChainInfo
from ccipdirectoryandconfigurationrestapiv1.models.lane_details import LaneDetails
from ccipdirectoryandconfigurationrestapiv1.models.off_ramp import OffRamp
from ccipdirectoryandconfigurationrestapiv1.models.on_ramp import OnRamp

lane_details = LaneDetails(
    source_chain=ChainInfo(
        chain_id=214,
        display_name='displayName6',
        selector='selector8',
        internal_id='internalId0',
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    destination_chain=ChainInfo(
        chain_id=250,
        display_name='displayName6',
        selector='selector8',
        internal_id='internalId0',
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    on_ramp=OnRamp(
        address='address0',
        version='version0',
        enforce_out_of_order=False,
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    off_ramp=OffRamp(
        address='address2',
        version='version2',
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    supported_tokens=[
        'supportedTokens7',
        'supportedTokens6'
    ],
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

