# storeTokenData

セッションデータを保存します


## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|tokenData | Object |&#42;| セッションのデータ |
|tokenData.accessToken | String |&#42;| アクセストークン |
|tokenData.expiresIn | String |&#42;| アクセストークンが有効期限切れになるまでの秒数 |
|tokenData.sessionId | String | | セッションID |



## 例
```javascript
api.authenticate(credential, function(response) {
  if (! response.error) {
    api.storeTokenData(response);
  }
});
```
