# listEndpoints

Retrieve a list of endpoints.
```text
GET https://your-host/your-mt-api.cgi/v1/endpoints
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|params | Object | | |
|params.includeComponents | String | | Comma separated component IDs to retrieve|
|params.excludeComponents | String | | Comma separated component IDs to exclude|
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
Retrieve all endpoints.

```javascript
api.listEndpoints(function(response) {
  for (var i = 0; i < response.items; i++) {
    var endpoint = response.items[i];
    // レスポンスデータを使った処理
  }
});
```

Retrieve endpoints only from specified module.

```javascript
api.listEndpoints({
  includeComponents: "your-extension-module"
}, function(response) {
  for (var i = 0; i < response.items; i++) {
    var endpoint = response.items[i];
    // レスポンスデータを使った処理
  }
});
```

Retrieve all endpoints except for core.

```javascript
api.listEndpoints({
  excludeComponents: "core"
}, function(response) {
  for (var i = 0; i < response.items; i++) {
    var endpoint = response.items[i];
    // レスポンスデータを使った処理
  }
});
```
