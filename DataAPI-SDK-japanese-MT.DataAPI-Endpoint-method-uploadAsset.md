# uploadAsset

ファイルをアップロードして、アイテムを新規作成します
<div class="highlight"><pre>POST https://your-host/your-mt-api.cgi/v1/sites/:site_id/assets/upload <a href="https://github.com/movabletype/Documentation/wiki/data-api-assets-upload">詳細</a></pre></div>
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| ブログID |
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestを利用してアップロードされた場合にはXMLHttpRequestが返ります。IFRAMEを利用した場合にはnullが返ります。

## 例
```javascript
var data = {
  file: getElementById("file-input").files[0], // File object
  path: "DIRECTORY",
  autoRenameIfExists: true,
  normalizeOrientation: true
};
api.uploadAsset(siteId, data, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```

Or

```javascript
var data = {
  file: getElementById("file-input"), // HTMLInputElement object
  path: "DIRECTORY",
  autoRenameIfExists: true,
  normalizeOrientation: true
};
api.uploadAsset(siteId, data, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }
 
  // レスポンスデータを使った処理
});
```
