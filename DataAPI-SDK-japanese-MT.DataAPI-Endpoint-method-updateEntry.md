# updateEntry

ブログ記事を更新します
```text
PUT https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries/:entry_id
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| ブログID |
|entryId | Number &#124; Object &#124; Function |&#42;| ブログ記事ID |
|entryData | Object &#124; HTMLFormElement |&#42;| 更新するブログ記事データ |
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.updateEntry(siteId, entryId, entryData, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
