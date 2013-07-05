# コンストラクタ

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|options|Object|&#42;|Options.|
|options.clientId|String|&#42;|Client ID<br />This value allows alphanumeric, (&#x5F;)underscore, (-)dash.|
|options.baseUrl|String|&#42;|The absolute CGI URL of the DataAPI.<br />(e.g. http://example.com/mt/mt-data-api.cgi)|
|options.format|String|&#42;|The format to serialize.|
|options.sessionStore|String|&#42;|The session store.<br />In browser, the cookie is used by default.|
|options.sessionDomain|String|&#42;|The session domain.<br />When using the cookie, this value is used as cookie domain.|
|options.sessionPath|String|&#42;|The session path.<br />When using the cookie, this value is used as cookie path.|
|options.async|String|&#42;|If true, use asynchronous XMLHttpRequest.<br />The default value is the true.|
|options.cache|String|&#42;|If false, add an additional parameter to request to avoid cache.<br />The default value is the false.|
|options.disableFormData|String|&#42;|If true, use FormData when available that.<br />The default value is the false.|

## 例

### Specify minimal options.
```javascript
var api = new DataAPI({
  clientId: "your-client-id",
  baseUrl:  "https://your-host/your-mt-api.cgi"
});
```

### Specify all options explicitly.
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

### Using as a library for Node.js
```javascript
var api = new DataAPI({
  clientId: "your-client-id",
  baseUrl:  "https://your-host/your-mt-api.cgi",
  sessionStore: "fs",
  sessionPath: "/home/your-login/.mt-data-api.json"
});
```
