# registerSessionStore

セッションを保存する方法を登録します
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|key | String |&#42;| キー |
|spec | Object |&#42;| |
|spec.save | String |&#42;| 保存メソッド|
|spec.restore | String |&#42;| 復元メソッド |
|spec.dispose | String |&#42;| 破棄メソッド |



## 例
```javascript
DataAPI.registerSessionStore("cookie", {
  save: function(name, data) {
      var o = this.o;
      Cookie.bake(name, data, o.sessionDomain, o.sessionPath);
  },
  fetch: function(name) {
      return Cookie.fetch(name).value;
  },
  remove: function(name) {
      var o = this.o;
      Cookie.bake(name, "", o.sessionDomain, o.sessionPath, new Date(0));
  }
});
```
