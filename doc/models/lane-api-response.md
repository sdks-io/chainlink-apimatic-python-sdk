
# Lane Api Response

*This model accepts additional fields of type Any.*

## Structure

`LaneApiResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata` | [`LaneMetadata`](../../doc/models/lane-metadata.md) | Required | - |
| `data` | [`Dict[str, LaneDetails]`](../../doc/models/lane-details.md) | Required | Lane data organized by dynamic lane keys (e.g., '1_to_56', 'ethereum-mainnet_to_polygon-mainnet') |
| `ignored` | [`List[LaneConfigError]`](../../doc/models/lane-config-error.md) | Required | List of lanes that could not be configured |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from ccipdirectoryandconfigurationrestapiv1.models.chain_info import ChainInfo
from ccipdirectoryandconfigurationrestapiv1.models.environment import Environment
from ccipdirectoryandconfigurationrestapiv1.models.lane_api_response import LaneApiResponse
from ccipdirectoryandconfigurationrestapiv1.models.lane_config_error import LaneConfigError
from ccipdirectoryandconfigurationrestapiv1.models.lane_details import LaneDetails
from ccipdirectoryandconfigurationrestapiv1.models.lane_metadata import LaneMetadata
from ccipdirectoryandconfigurationrestapiv1.models.off_ramp import OffRamp
from ccipdirectoryandconfigurationrestapiv1.models.on_ramp import OnRamp

lane_api_response = LaneApiResponse(
    metadata=LaneMetadata(
        environment=Environment.MAINNET,
        timestamp=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
        request_id='000009f4-0000-0000-0000-000000000000',
        ignored_lane_count=186,
        valid_lane_count=156,
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    data={
        'key0': LaneDetails(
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
                'supportedTokens1',
                'supportedTokens0'
            ],
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    },
    ignored=[
        LaneConfigError(
            source_chain='sourceChain4',
            destination_chain='destinationChain4',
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

