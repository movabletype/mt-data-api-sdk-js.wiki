# listCategories

カテゴリの一覧を取得します
```text
GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/categories
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| ブログID |
|params | Object | | オプション |
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.listCategories(siteId, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```

Or

```javascript
var params = {
  fields: "label,description,parent"
};
api.listCategories(siteId, params, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```
