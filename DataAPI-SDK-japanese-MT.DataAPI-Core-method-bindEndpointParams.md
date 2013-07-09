# bindEndpointParams

エンドポイントのURLの仕様にパラメータを埋め込みます
 
## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|route | String |&#42;| URLの仕様 |
|params | Object |&#42;| パラメータ |
|params.{key}|Number &#124; Object &#124; Function |&#42;| 埋め込む値 |



## 戻り値
String: パラメータの埋め込まれたエンドポイントのURL

## 例
```javascript
var route = "/sites/:site_id/entries/:entry_id/comments/:comment_id";
api.bindEndpointParams(route, {
  blog_id: 1,
  entry_id: {id: 1},
  comment_id: functioin(){ return 1; }
});
```
