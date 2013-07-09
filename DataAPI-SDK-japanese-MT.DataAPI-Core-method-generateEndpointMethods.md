# generateEndpointMethods

オブジェクトにエンドポイントにアクセスするメソッドを追加します
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|endpoints | Array.Object |&#42;| |
|endpoints.{i}|Object |&#42;| エンドポイントの仕様 |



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
