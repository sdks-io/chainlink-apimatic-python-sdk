
# Fee Token Enriched

*This model accepts additional fields of type Any.*

## Structure

`FeeTokenEnriched`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `symbol` | `str` | Required | Token symbol (e.g., LINK, WETH) |
| `name` | `str` | Required | Token name (e.g., Chainlink, Wrapped Ether) |
| `address` | `str` | Required | Token contract address on this chain |
| `decimals` | `int` | Required | Number of decimals for the token<br><br>**Constraints**: `>= 0`, `<= 18` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from ccipdirectoryandconfigurationrestapiv1.models.fee_token_enriched import FeeTokenEnriched

fee_token_enriched = FeeTokenEnriched(
    symbol='symbol8',
    name='name6',
    address='address2',
    decimals=18,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

