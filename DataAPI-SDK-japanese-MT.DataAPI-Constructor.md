# コンストラクタ

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|options|Object|&#42;|オプション|
|options.clientId|String|&#42;|クライアントID<br />アルファベット、(&#x5F;)アンダースコア、(-)ダッシュ、で構成された任意の文字列を指定できます|
|options.baseUrl|String|&#42;|DataAPIのCGIへの絶対パス<br />(例: http://example.com/mt/mt-data-api.cgi)|
|options.format|String|&#42;|データをシリアライズするフォーマット|
|options.sessionStore|String|&#42;|セッション情報の保存方法<br />デフォルトでは、ブラウザではクッキーが利用されます|
|options.sessionDomain|String|&#42;|セッションのドメイン<br />クッキーを利用する場合、クッキーのドメインとして利用されます|
|options.sessionPath|String|&#42;|セッションのパス<br />クッキーを利用する場合、クッキーのパスとして利用されます|
|options.async|String|&#42;|真の場合、非同期でHTTPリクエストを送信します<br />デフォルト値は真です|
|options.cache|String|&#42;|偽の場合、HTTPリクエストにキャッシュを回避するためのパラメータが自動で付加されます<br />デフォルト値は偽です|
|options.disableFormData|String|&#42;|偽の場合、ブラウザに実装されていればHTTPリクエストの送信時にFormDataオブジェクトを利用します<br />デフォルト値は偽です|

## 例

### 最小限のオプションを指定
```javascript
var api = new DataAPI({
  clientId: "your-client-id",
  baseUrl:  "https://your-host/your-mt-api.cgi"
});
```

### 全てのオプションを指定
```javascript
var api = new DataAPI({
  clientId: "your-client-id",
  baseUrl:  "https://your-host/your-mt-api.cgi",
  format: "json",
  sessionStore: "cookie",
  sessionDomain: "your-host",
  sessionPath: "/client-app/",
  async: true,
  cache: false,
  disableFormData: false
});
```

### Node.js で利用する場合の指定
```javascript
var api = new DataAPI({
  clientId: "your-client-id",
  baseUrl:  "https://your-host/your-mt-api.cgi",
  sessionStore: "fs",
  sessionPath: "/home/your-login/.mt-data-api.json"
});
```
