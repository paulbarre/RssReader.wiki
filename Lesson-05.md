# RSSフィードの取得

## jQueryを設定する

head のところにCDNからjQueryを取得します。

```html
<head>
    ...
    
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.1.1/jquery.min.js"></script>
</head>
```

## スクリプトの準備

jsのフォルダーの下に、main.jsファイルを作成します。

このスクリプトはページのメインコードにします。ページのDOMが準備した次第に実行するために、下記の関数を入れます。

```javascript
$(document).ready(function () {
    // ...
});
```

同じのフォルダーでfeed.jsを追加します。このファイルではフィード用の関数を開発します。

フィードをダウンロードするための関数を追加します。

```javascript
function downloadFeed(url) {
    // ...
}
```

プロジェクトにスクリプトを追加しましたので、index.htmlに追加します。

```html
<head>
    ...
    
    <script src="js/main.js"></script>
    <script src="js/feed.js"></script>
</head>
```

## フィード取得

まだフィードの気に入りを開発していませんので、ダミーとしてはてなフィードを使います。

```javascript
// main.js
$(document).ready(function () {
    var feed_url = 'http://feeds.feedburner.com/hatena/b/hotentry';
    
    downloadFeed(feed_url);
});
```

