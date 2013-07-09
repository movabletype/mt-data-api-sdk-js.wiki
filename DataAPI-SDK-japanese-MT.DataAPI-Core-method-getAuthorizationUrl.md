# getAuthorizationUrl

認証を行うURLを取得します
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|redirectUrl | String |&#42;| 認証に成功した場合に、ここで指定した値の後ろに"#&#95;login"を付加したURLにリダイレクトされます |



## 戻り値
String: 認証を行うURL

## 例
```javascript
var api = new DataAPI({
  baseUrl:  "https://your-host/your-mt-api.cgi",
  clientId: "your-client-id"
});

// "https://your-host/your-mt-api.cgi/v1/authorization/?clientId=your-client-id&redirectUrl=https://your-host/your-app/"
var url = api.getAuthorizationUrl("https://your-host/your-app/"));
```
