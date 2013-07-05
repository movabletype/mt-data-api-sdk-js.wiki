# on

Register callback to instance.
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|key | String |&#42;| Event name|
|callback | Function |&#42;| Callback function|





## 例
```javascript
var callback = function() {
  // Do stuff
};
api.on(eventName, callback);
```

## See also

[[Events|DataAPI SDK japanese MT.DataAPI#wiki-Events]]
