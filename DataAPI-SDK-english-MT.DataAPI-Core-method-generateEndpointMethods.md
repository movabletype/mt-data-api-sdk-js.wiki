# generateEndpointMethods

Generate methods to access endpoint.
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|endpoints | Array.Object | yes | Endpoints to register|
|endpoints.{i}|Object | yes||





## Example
```javascript
api.generateEndpointMethods([
  {
      "id": "list_entries",
      "route": "/sites/:site_id/entries",
      "verb": "GET",
  },
  {
      "id": "create_entry",
      "route": "/sites/:site_id/entries",
      "verb": "POST",
      "resources": [
          "entry"
      ]
  }
]);
```
