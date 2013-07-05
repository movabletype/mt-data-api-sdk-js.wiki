# registerSessionStore

Register session store.
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|key | String |*| Format name|
|spec | Object |*| Format spec|
|spec.save | String |*||
|spec.restore | String |*||
|spec.dispose | String |*||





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
