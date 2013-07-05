# on

全てのインスタンスで実行されるグローバルなコールバックを登録します
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|key | String |&#42;| イベント名 |
|callback | Function |&#42;| コールバック |





## 例
```javascript
var callback = function() {
  // Do stuff
};
DataAPI.on(eventName, callback);
```

## See also

[[Events|DataAPI SDK japanese MT.DataAPI#wiki-Events]]
