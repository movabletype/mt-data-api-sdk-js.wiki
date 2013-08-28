# listEndpoints

エンドポイントの一覧を取得します
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/endpoints <a href="https://github.com/movabletype/Documentation/wiki/data-api-system-listendpoints">詳細</a></pre></div>
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|params | Object |  |
|params.includeComponents | String | | 結果に含めるコンポーネントのIDのリスト(カンマ区切り) |
|params.excludeComponents | String | | 結果から除外するコンポーネントのIDのリスト(カンマ区切り) |
|callback | Function | no| |



## Returns
XMLHttpRequest: XMLHttpRequestオブジェクト

## Example
全てのエンドポイントを取得する

```javascript
api.listEndpoints(function(response) {
  for (var i = 0; i < response.items; i++) {
    var endpoint = response.items[i];
    // 各エンドポイントに対する処理
  }
});
```

指定したコンポーネント(プラグイン)で追加されたエンドポイントだけを取得する　

```javascript
api.listEndpoints({
  includeComponents: "your-extension-module"
}, function(response) {
  for (var i = 0; i < response.items; i++) {
    var endpoint = response.items[i];
    // 各エンドポイントに対する処理
  }
});
```

MT本体に含まれるエンドポイントを除外して、コンポーネント(プラグイン)で追加されたエンドポイントだけを取得する

```javascript
api.listEndpoints({
  excludeComponents: "core"
}, function(response) {
  for (var i = 0; i < response.items; i++) {
    var endpoint = response.items[i];
    // 各エンドポイントに対する処理
  }
});
```
