# createComment

Create a new comment.
```text
POST https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries/:entry_id/comments
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| ブログID |
|entryId | Number &#124; Object &#124; Function |&#42;| ブログ記事ID |
|commentData | Object &#124; HTMLFormElement |&#42;| A comment data|
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.createComment(siteId, entryId, commentData, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
