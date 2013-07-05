# bindEndpointParams

Bind parameters to route spec.
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|route | String |&#42;| Specification of route|
|params | Object |&#42;| parameters|
|params.{key}|Number &#124; Object &#124; Function |&#42;| Value to bind|



## Returns
String: Endpoint to witch parameters was bound

## 例
```javascript
var route = "/sites/:site_id/entries/:entry_id/comments/:comment_id";
api.bindEndpointParams(route, {
  blog_id: 1,
  entry_id: {id: 1},
  comment_id: functioin(){ return 1; }
});
```
