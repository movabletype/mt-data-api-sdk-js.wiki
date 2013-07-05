# generateEndpointMethods

Generate methods to access endpoint.
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|endpoints | Array.Object |&#42;| Endpoints to register|
|endpoints.{i}|Object |&#42;||





## 例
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
