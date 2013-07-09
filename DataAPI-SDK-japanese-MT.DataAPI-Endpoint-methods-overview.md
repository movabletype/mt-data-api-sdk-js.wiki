# 概要 - エンドポイントにアクセスするメソッド

## メソッドパラメータ

エンドポイントの仕様の中の `route` 要素 (例えば `/:site_id/entries`) に含まれる、`:site_id` のような部分をメソッドパラメータと呼びます。

エンドポイントにアクセスするメソッドに関しては、以下のように様々な形式でこのメソッドパラメータを指定することができます。

### 数値

```javascript
var siteId = 1;
api.listEntries(siteId, function(response) {
  // レスポンスデータを使った処理
});
```

### Object

```javascript
var site = {
  id: 1
};
api.listEntries(site, function(response) {
  // レスポンスデータを使った処理
});
```

### 関数

```javascript
var siteId = function() { return 1 };
api.listEntries(siteId, function(response) {
  // レスポンスデータを使った処理
});
```

### `id`プロパティが関数であるオブジェクト

```javascript
var site = {
  id: function() { return 1 }
};
api.listEntries(site, function(response) {
  // レスポンスデータを使った処理
});
```

## クエリパラメータとリクエストボディ

クエリパラメータやリクエストボディは以下のように様々な形式で指定することができます。

### 文字列

```javascript
var query = 'search=QUERY';
api.listEntries(site, query, function(response) {
  // レスポンスデータを使った処理
});
```

### Object

```javascript
var query = {
  search: 'QUERY'
};
api.listEntries(site, query, function(response) {
  // レスポンスデータを使った処理
});
```

### HTMLFormElementオブジェクト

```html
<form id="search-form">
  <input type="text" name="search" />
</form>
<script type="text/javascript">
var query = document.getElementById('search-form');
api.listEntries(site, query, function(response) {
  // レスポンスデータを使った処理
});
</script>
```

### FormDataオブジェクト

```javascript
// This code requires that your browser had implemented FormData.
var query = new FormData();
query.append('search', 'query');
api.listEntries(site, query, function(response) {
  // レスポンスデータを使った処理
});
```

## リクエストボディで指定するリソース

新規作成時やアップデート時に指定するリソースは、以下のように様々な形式で指定することができます。

### Object

```javascript
// データの内容は正確である必要はなく、
// 必要なデータのみが入った Object で問題はありません。
// また不必要なデータが入っていても問題はありません。
var data = {
  title: 'TITLE',
  body: 'BODY'
};
api.updateEntry(site, entryId, data, function(response) {
  // レスポンスデータを使った処理
});
```

APIから取得したデータをそのまま渡すこともできます。

```javascript
api.getEntry(site, entryId, function(entry) {
  entry.title = 'UPDATED TITLE';
  api.updateEntry(site, entryId, entry, function(response) {
    // レスポンスデータを使った処理
  });
});
```

### HTMLFormElementオブジェクト

```html
<form id="entry-form">
  <input type="text" name="title" />
  <textarea name="body" />
</form>
<script type="text/javascript">
var data = document.getElementById('entry-form');
api.createEntry(site, data, function(response) {
  // レスポンスデータを使った処理
});
</script>
```

## ファイルの送信

ファイルに関してもいくつかの方法で指定することができます。

ただどの方法を利用する場合においても、ファイルの指定に関しては一つ注意の必要な点があります。それは、IEではJavaScriptでファイル選択ダイアログを開いた場合に、セキュリティ上の制限からJavaScriptでファイルを送信することができなくなります。

例えば以下のコードで送信しようとした場合、IEではセキュリティエラーが発生します。
```html
<form>
  <input type="file" name="file" id="file" />
</form>
<a href="#" id="select-file">Select file</a>
<script type="text/javascript">
document.getElementById("select-file").onclick = function() {
  getElementById("file").click();
  return false;
};

var data = {
  file: getElementById("file").files[0],
};
api.uploadAsset(siteId, data, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
</script>
```

このケースでは、以下のようにLABEL要素を使って書き換えることでこの制限を回避することができます。

```html
<form>
  <input type="file" name="file" id="file" />
</form>
<label for="file">Select file</label>
<script type="text/javascript">
var data = {
  file: getElementById("file").files[0],
};
api.uploadAsset(siteId, data, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
</script>
```

以下、ファイルの指定方法の説明になります

### Fileオブジェクト

```javascript
var data = {
  file: getElementById('file-input').files[0]
};
api.uploadAsset(siteId, data, function(response) {
  // レスポンスデータを使った処理
});
```

### HTMLInputElementオブジェクト

```javascript
var data = {
  file: getElementById('file-input')
};
api.uploadAsset(siteId, data, function(response) {
  // レスポンスデータを使った処理
});
```

### HTMLFormElementオブジェクト

```html
<form id="asset-form">
  <input type="file" name="file" />
</form>
<script type="text/javascript">
var data = document.getElementById('asset-form');
api.createEntry(site, data, function(response) {
  // レスポンスデータを使った処理
});
</script>
```

## レスポンスデータ

### 成功時

```javascript
api.createEntry(site, data, function(response) {
  console.log(response); // デシリアライズされたレスポンスデータ
});
```

### エラー発生時

```javascript
api.createEntry(site, data, function(response) {
  if (response.error) {
    console.log(response.error.code);    // HTTPレスポンスコード
    console.log(response.error.message); // エラーメッセージ
    console.log(response.error.data);    // 現在のエラーがエラーに関する追加のデータを持っている場合
  }
});
```
