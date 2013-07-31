# コンストラクタ

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|options|Object|&#42;|オプション|
|options.clientId|String|&#42;|クライアントID<br />アルファベット、(&#x5F;)アンダースコア、(-)ダッシュ、で構成された任意の文字列を指定できます|
|options.baseUrl|String|&#42;|DataAPIのCGIへの絶対パス<br />(例: http://example.com/mt/mt-data-api.cgi)|
|options.format|String||データをシリアライズするフォーマット|
|options.sessionStore|String||セッション情報の保存方法<br />デフォルトでは、ブラウザではクッキーが利用されます|
|options.sessionDomain|String||セッションのドメイン<br />クッキーを利用する場合、クッキーのドメインとして利用されます|
|options.sessionPath|String||セッションのパス<br />クッキーを利用する場合、クッキーのパスとして利用されます|
|options.async|String||真の場合、非同期でHTTPリクエストを送信します<br />デフォルト値は真です|
|options.cache|String||偽の場合、HTTPリクエストにキャッシュを回避するためのパラメータ"&#x5F;"が自動で付加されます<br />デフォルト値は真です|
|options.disableFormData|String||偽の場合、ブラウザに実装されていればHTTPリクエストの送信時にFormDataオブジェクトを利用します<br />デフォルト値は偽です|

## 例

### 最小限のオプションを指定
```javascript
var api = new MT.DataAPI({
  clientId: "your-client-id",
  baseUrl:  "https://your-host/mt/mt-data-api.cgi"
});
```

### 全てのオプションを指定
```javascript
var api = new MT.DataAPI({
  clientId: "your-client-id",
  baseUrl:  "https://your-host/mt/mt-data-api.cgi",
  format: "json",
  sessionStore: "cookie",
  sessionDomain: "your-host",
  sessionPath: "/client-app/",
  async: true,
  cache: true,
  disableFormData: false
});
```

### Node.js で利用する場合の指定
```javascript
var api = new MT.DataAPI({
  clientId: "your-client-id",
  baseUrl:  "https://your-host/mt/mt-data-api.cgi",
  sessionStore: "fs",
  sessionPath: "/home/your-login/.mt-data-api.json"
});
```