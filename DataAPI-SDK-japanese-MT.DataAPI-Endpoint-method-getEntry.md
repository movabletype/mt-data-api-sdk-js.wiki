# getEntry

ブログ記事の情報を取得します
```text
GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries/:entry_id
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| ブログID |
|entryId | Number &#124; Object &#124; Function |&#42;| ブログ記事ID |
|params | Object | | オプション |
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.getEntry(siteId, entryId, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```

Or

```javascript
api.getEntry(siteId, entryId, {fields: "title,permalink,date"}, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
