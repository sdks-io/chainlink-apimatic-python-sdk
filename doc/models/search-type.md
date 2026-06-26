
# Search Type

The detected type of search query. 'selector' for CCIP selectors (>17 digits), 'chainId' for chain IDs (≤17 digits or Solana base58), 'internalId' for kebab-case identifiers, 'displayName' for fuzzy text search.

## Enumeration

`SearchType`

## Fields

| Name |
|  --- |
| `SELECTOR` |
| `CHAINID` |
| `INTERNALID` |
| `DISPLAYNAME` |

## Example

```python
from ccipdirectoryandconfigurationrestapiv1.models.search_type import SearchType

search_type = SearchType.SELECTOR
```

