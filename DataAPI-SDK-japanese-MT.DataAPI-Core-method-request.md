# request

Execute function with specified options.
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|method | String |&#42;| Request method|
|endpoint | String |&#42;| Endpoint to request|
|queryParameter | String &#124; Object | | |
|requestData | String &#124; Object &#124; HTMLFormElement &#124; FormData | | |
|requestData.{the-key-requires-json-text}|String &#124; Object &#124; HTMLFormElement | | Can specify json-text value by string or object or HTMLFormElement. Serialize automatically if object or HTMLFormElement is passed.|
|requestData.{the-key-requires-file}|HTMLInputElement &#124; File | | Can specify file value by HTMLInputElement or File object.|
|callback | Function | | |



## 戻り値
XMLHttpRequest | null: Return XMLHttpRequest if request is sent
  via XMLHttpRequest. Return null if request is not sent
  via XMLHttpRequest (e.g. sent via iframe).

## 例
```javascript
var verb  = 'GET',
    route = '/sites/1/entries',
    query = {
      search: 'QUERY'
    };
api.request(verb, route, query, function(response) {
  // Do stuff
});
```
