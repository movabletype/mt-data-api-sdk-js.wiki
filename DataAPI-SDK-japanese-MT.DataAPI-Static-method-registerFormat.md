# registerFormat

データをシリアライズするためのフォーマットを登録します
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|key | String |&#42;| キー |
|spec | Object |&#42;| |
|spec.fileExtension | String |&#42;| 拡張子 |
|spec.mimeType | String |&#42;| MIMEタイプ |
|spec.serialize | String |&#42;| シリアライズメソッド|
|spec.unserialize | String |&#42;| アンシリアライズメソッド|





## 例
```javascript
DataAPI.registerFormat("json", {
  fileExtension: "json",
  mimeType: "application/json",
  serialize: function() {
      return JSON.stringify.apply(JSON, arguments);
  },
  unserialize: function() {
      return JSON.parse.apply(JSON, arguments);
  }
});
```
