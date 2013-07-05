# on

Register global level callback.
The callback registered with this method is called by all the instances of DataAPI.
 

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
DataAPI.on(eventName, callback);
```

## See also

[[Events|DataAPI SDK japanese MT.DataAPI#wiki-Events]]
