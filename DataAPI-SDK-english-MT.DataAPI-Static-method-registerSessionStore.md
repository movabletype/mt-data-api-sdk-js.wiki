# registerSessionStore

Register session store.
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|key | String | yes | Format name|
|spec | Object | yes | Format spec|
|spec.save | String | yes||
|spec.restore | String | yes||
|spec.dispose | String | yes||





## Example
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
