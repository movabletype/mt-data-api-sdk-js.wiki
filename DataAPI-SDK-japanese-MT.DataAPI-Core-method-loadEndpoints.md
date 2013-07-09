# loadEndpoints

エンドポイントにアクセスするメソッドを動的に追加します。
このメソッドは同期的に実行されます。
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|params | Object | | |
|params.includeComponents | String | | ロード対象のコンポーネントのIDのリスト(カンマ区切り) |
|params.excludeComponents | String | | ロード対象から除外するコンポーネントのIDのリスト(カンマ区切り) |



## 例
指定したコンポーネント(プラグイン)で追加されたエンドポイントだけをロードする

```javascript
api.loadEndpoints({
  includeComponents: 'your-extension-module'
});
api.getDataViaYourExtensionModule(function(response) {
  // 各エンドポイントに対する処理
});
```

MT本体に含まれるエンドポイントを除外して、コンポーネント(プラグイン)で追加されたエンドポイントだけをロードする

```javascript
api.loadEndpoints({
  excludeComponents: 'core'
});
api.getDataViaYourExtensionModule(function(response) {
  // 各エンドポイントに対する処理
});
```
