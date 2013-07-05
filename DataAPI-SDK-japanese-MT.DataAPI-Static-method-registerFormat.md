# registerFormat

Register formats that serialize data.
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|key | String |&#42;| Format name|
|spec | Object |&#42;| Format spec|
|spec.fileExtension | String |&#42;| Extension|
|spec.mimeType | String |&#42;| MIME type|
|spec.serialize | String |&#42;||
|spec.unserialize | String |&#42;||





## 例
```javascript
DataAPI.registerFormat("json", {
  fileExtension: 'json',
  mimeType: 'application/json',
  serialize: function() {
      return JSON.stringify.apply(JSON, arguments);
  },
  unserialize: function() {
      return JSON.parse.apply(JSON, arguments);
  }
});
```
