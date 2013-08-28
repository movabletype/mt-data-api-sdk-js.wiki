# getToken

現在の(既に認証済みの)セッションからアクセストークンを取得します

<div class="highlight"><pre>POST https://your-host/your-mt-api.cgi/v1/token <a href="https://github.com/movabletype/Documentation/wiki/data-api-authentication-token">詳細</a></pre></div>

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.getToken(function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```