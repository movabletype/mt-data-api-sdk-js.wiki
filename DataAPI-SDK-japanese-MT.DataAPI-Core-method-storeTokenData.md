# storeTokenData

Store token data via current session store.
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|tokenData | Object |*| The token data|
|tokenData.accessToken | String |*| access token|
|tokenData.expiresIn | String |*| The number of seconds
    until access token becomes invalid|
|tokenData.sessionId | String |*|[optional] session ID|





## 例
```javascript
api.authenticate(credential, function(response) {
  if (! response.error) {
    api.storeTokenData(response);
  }
});
```
