# Tokens

Token information endpoints

```python
tokens_api = client.tokens
```

## Class Name

`TokensApi`


# Get Tokens

Returns information about Cross-Chain Interoperability Protocol (CCIP) supported tokens. The response includes token details organized by token symbol, with chain-specific information nested under each token and indexed by chain ID or selector (depending on the outputKey parameter).

```python
def get_tokens(self,
              environment,
              token_id=None,
              chain_id=None,
              output_key="chainId")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `environment` | [`Environment3`](../../doc/models/environment-3.md) | Query, Required | The network environment to query |
| `token_id` | `str` | Query, Optional | Filter by token canonical identifier (e.g., "LINK" for Chainlink token, or "LINK,ETH" for multiple tokens) |
| `chain_id` | `str` | Query, Optional | Filter by chain ID where the token is supported (e.g., "1" for Ethereum, or "1,56" for Ethereum and BSC) |
| `output_key` | [`OutputKey`](../../doc/models/output-key.md) | Query, Optional | Key to use for organizing the response data<br><br>**Default**: `"chainId"` |

## Response Type

**200**: Successful response with token data

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`TokenApiResponse`](../../doc/models/token-api-response.md).

## Example Usage

```python
environment = Environment3.MAINNET

token_id = 'LINK,ETH'

chain_id = '1,56'

output_key = OutputKey.CHAINID

result = tokens_api.get_tokens(
    environment,
    token_id=token_id,
    chain_id=chain_id,
    output_key=output_key
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request parameters | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Internal server error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

