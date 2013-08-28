# publishEntries

静的アーカイブを再構築します
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/publish/entries <a href="https://github.com/movabletype/Documentation/wiki/data-api-publish-entries">詳細</a></pre></div>
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|params | Object | * | オプション |
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.publishEntries({ids: "1,2,3"}, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  if (response.status === 'Rebuilding') {
    if (response.restIds) {
      // ブログ記事アーカイブを再構築しています
    else {
      // インデックステンプレートを再構築しています
    }
  }
  else if (response.status === 'Complete') {
    // 再構築が完了しました
  }
});
```
