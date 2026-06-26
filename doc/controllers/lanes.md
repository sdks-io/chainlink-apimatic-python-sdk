# Lanes

Cross-chain lane information endpoints

```python
lanes_api = client.lanes
```

## Class Name

`LanesApi`


# Get Lanes

Returns information about Cross-Chain Interoperability Protocol (CCIP) lanes between supported chains. Each lane represents a unidirectional connection from a source chain to a destination chain, with associated onRamp and offRamp contracts and supported tokens.

```python
def get_lanes(self,
             environment,
             source_chain_id=None,
             destination_chain_id=None,
             source_selector=None,
             destination_selector=None,
             source_internal_id=None,
             destination_internal_id=None,
             version=None,
             output_key="chainId")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `environment` | [`Environment3`](../../doc/models/environment-3.md) | Query, Required | The network environment to query |
| `source_chain_id` | `str` | Query, Optional | Filter by source chain ID. Multiple chain IDs can be specified using comma-separated values |
| `destination_chain_id` | `str` | Query, Optional | Filter by destination chain ID. Multiple chain IDs can be specified using comma-separated values |
| `source_selector` | `str` | Query, Optional | Filter by source chain CCIP selector. Multiple selectors can be specified using comma-separated values |
| `destination_selector` | `str` | Query, Optional | Filter by destination chain CCIP selector. Multiple selectors can be specified using comma-separated values |
| `source_internal_id` | `str` | Query, Optional | Filter by source chain internal identifier. Multiple IDs can be specified using comma-separated values |
| `destination_internal_id` | `str` | Query, Optional | Filter by destination chain internal identifier. Multiple IDs can be specified using comma-separated values |
| `version` | `str` | Query, Optional | Filter by lane version. Only lanes where both onRamp and offRamp match the specified version will be returned |
| `output_key` | [`OutputKey`](../../doc/models/output-key.md) | Query, Optional | Key format to use for organizing the lane keys in the response<br><br>**Default**: `"chainId"` |

## Response Type

**200**: Successful response with lane data

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`LaneApiResponse`](../../doc/models/lane-api-response.md).

## Example Usage

```python
environment = Environment3.MAINNET

source_chain_id = '1,56'

destination_chain_id = '137,42161'

source_selector = '5009297550715157269'

destination_selector = '4949039107694359620'

source_internal_id = 'ethereum-mainnet'

destination_internal_id = 'polygon-mainnet'

version = '1.6.0'

output_key = OutputKey.CHAINID

result = lanes_api.get_lanes(
    environment,
    source_chain_id=source_chain_id,
    destination_chain_id=destination_chain_id,
    source_selector=source_selector,
    destination_selector=destination_selector,
    source_internal_id=source_internal_id,
    destination_internal_id=destination_internal_id,
    version=version,
    output_key=output_key
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Example Response *(as JSON)*

```json
{
  "metadata": {
    "environment": "mainnet",
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "123e4567-e89b-12d3-a456-426614174000",
    "ignoredLaneCount": 0,
    "validLaneCount": 2
  },
  "data": {
    "1_to_56": {
      "sourceChain": {
        "chainId": 1,
        "displayName": "Ethereum Mainnet",
        "selector": "5009297550715157269",
        "internalId": "ethereum-mainnet"
      },
      "destinationChain": {
        "chainId": 56,
        "displayName": "BNB Smart Chain",
        "selector": "13264668187771770619",
        "internalId": "bsc-mainnet"
      },
      "onRamp": {
        "address": "0x925228D7B82d883Dde340A55Fe8e6dA56244A22C",
        "version": "1.6.0",
        "enforceOutOfOrder": false
      },
      "offRamp": {
        "address": "0xdf85c8381954694E74abD07488f452b374A4B4cC",
        "version": "1.6.0"
      },
      "supportedTokens": [
        "LINK",
        "CCIP-BnM",
        "USDC"
      ]
    },
    "1_to_137": {
      "sourceChain": {
        "chainId": 1,
        "displayName": "Ethereum Mainnet",
        "selector": "5009297550715157269",
        "internalId": "ethereum-mainnet"
      },
      "destinationChain": {
        "chainId": 137,
        "displayName": "Polygon Mainnet",
        "selector": "4051577828743386545",
        "internalId": "polygon-mainnet"
      },
      "onRamp": {
        "address": "0x3df8dAe2d123081c4D5E946E655F7c109B9Dd630",
        "version": "1.5.0"
      },
      "offRamp": {
        "address": "0x0af338C8545eb6265FedC01BEca4cAe0d94DA9Da",
        "version": "1.5.0"
      },
      "supportedTokens": [
        "LINK",
        "USDC"
      ]
    }
  },
  "ignored": []
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request - invalid parameters | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Internal server error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

