# createReplyComment

返信コメントを新規作成します
<div class="highlight"><pre>POST https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries/:entry_id/comments/:comment_id/replies <a href="https://github.com/movabletype/Documentation/wiki/data-api-comments-reply">詳細</a></pre></div>
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| ブログID |
|entryId | Number &#124; Object &#124; Function |&#42;| ブログ記事ID |
|commentId | Number &#124; Object &#124; Function |&#42;| 返信先コメントID |
|commentData | Object &#124; HTMLFormElement |&#42;| 作成するコメントデータ |
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.createReplyComment(siteId, entryId, commentId, commentData, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```
