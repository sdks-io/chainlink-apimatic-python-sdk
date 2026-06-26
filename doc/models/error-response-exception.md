
# Error Response Exception

*This model accepts additional fields of type Any.*

## Structure

`ErrorResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `error` | `str` | Required | Error type identifier |
| `message` | `str` | Required | Human-readable error message |
| `request_id` | `uuid\|str` | Optional | Unique identifier for the request, useful for debugging and support |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
try:
    # make the API call
except ErrorResponseException as e:
    print(e)
except ApiException as e:
    print(e)
```

