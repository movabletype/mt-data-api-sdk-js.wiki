# Constructor

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|options|Object|yes|Options.|
|options.clientId|String|yes|Client ID<br />This value allows alphanumeric, (&#x5F;)underscore, (-)dash.|
|options.baseUrl|String|yes|The absolute CGI URL of the DataAPI.<br />(e.g. http://example.com/mt/mt-data-api.cgi)|
|options.format|String|yes|The format to serialize.|
|options.sessionStore|String|yes|The session store.<br />In browser, the cookie is used by default.|
|options.sessionDomain|String|yes|The session domain.<br />When using the cookie, this value is used as cookie domain.|
|options.sessionPath|String|yes|The session path.<br />When using the cookie, this value is used as cookie path.|
|options.async|String|yes|If true, use asynchronous XMLHttpRequest.<br />The default value is the true.|
|options.cache|String|yes|If false, add an additional parameter to request to avoid cache.<br />The default value is the false.|
|options.disableFormData|String|yes|If true, use FormData class when available that.<br />The default value is the false.|

## Example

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
