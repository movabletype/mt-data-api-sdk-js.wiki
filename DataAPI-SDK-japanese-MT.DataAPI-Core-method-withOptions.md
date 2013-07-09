# withOptions

一時的にオプションを上書きした状態で関数を実行します
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|option | Option |&#42;| 上書きするオプション |
|func | Function |&#42;| 上書きした状態で実行する関数 |



## 戻り値
指定された関数の戻り値

## 例
```javascript
// 現在のオブジェクトは {async: true} で作成されいて、
// エンドポイントへのアクセスは非同期で実行されます
api.withOptions({async: false}, function() {
  api.listEntries(1, function() {
    // ここでは {async: false}、つまり同期的に実行されます
  });
});
api.listEntries(1, function() {
  // ここでは {async: true}、つまり非同期的に実行されます
});
```
