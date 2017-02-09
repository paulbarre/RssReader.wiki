# jQueryを設定する

`head` のところにCDNからjQueryを取得します。

```html
<head>
    ...
    
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.1.1/jquery.min.js"></script>
</head>
```

# スクリプトの準備

`js`のフォルダーの下に、`main.js`ファイルを作成します。

このスクリプトはページのメインコードにします。ページのDOMが準備した次第に実行するために、下記の関数を入れます。

```javascript
$(document).ready(function () {
    // ...
});
```

同じのフォルダーで`feed.js`を追加します。このファイルではフィード用の関数を開発します。

フィードをダウンロードするための関数を追加します。

```javascript
function downloadFeed(url) {
    // ...
}
```

プロジェクトにスクリプトを追加しましたので、`index.html`に追加します。

```html
<head>
    ...
    
    <script src="js/main.js"></script>
    <script src="js/feed.js"></script>
</head>
```

# フィード取得

まだフィードの気に入りを開発していませんので、ダミーとしてはてなフィードを使います。

`main.js`でフィードダウンロードをする関数を呼びます。

```javascript
$(document).ready(function () {
    var feed_url = 'http://feeds.feedburner.com/hatena/b/hotentry';
    
    downloadFeed(feed_url);
});
```

フィードをダウンロードするため、Ajaxのリクエストを使います。`feed.js`の`downloadFeed`関数にjQueryの`ajax`メソッドを準備します。

```javascript
function downloadFeed(url) {

    console.log('-- ダウンロード: ' + url);

    $.ajax({
        url: url,
        type: 'GET',
        dataType: 'xml',

        success: function() {
            console.log('-- ダウンロードを成功しました。');
        },

        error: function() {
            console.log('-- ダウンロードを失敗しました。');
        }
    });
}
```

動作を確認するため、`console.log`を使って、成功したか失敗したか、すぐにわかりますね。

バウザーのデバッグツールを開いてるままで、ページをリフレッシュしますと、、、

下記の画像の通りにエラーが発生するはずです。

<img src="https://raw.githubusercontent.com/wiki/paulbarre/RssReader/images/CORS error.png" width="500px">

```
TODO: エラーの説明
http://dev.classmethod.jp/cloud/cors-cross-origin-resource-sharing-cross-domain/
```

# フィード取得（2）

このチュートリアルではフロントエンドしか集中していますので、自分のサーバの開発ではなく、無料のサービスを利用します。

YahooさんのRSS取得のサービス、YQL（Yahoo Query Language）を使って、フィードの取得ができます。

実際に、ajaxのリクエストはYahooのサーバURLにアクセスし、リクエストのGETパラメータで欲しいフィードURLを伝えます。

このGETパラメータの中でYQLを使います。YQLはデータベースのSQL（Structured Query Language）をベースにしています。今回はSQLの説明をしませんので、シンプルに使いましょう。

YQLのリンクはこの形で書きます：

`https://query.yahooapis.com/v1/public/yql?q= + [YQL（SQLベース）リクエスト] + &format=[json又はxml、ダウンロードの結果のフォーマットです]`

フィードの全体のページが欲しいですから、YQLのリクエストはこちらにします：

```sql
SELECT * FROM feednormalizer WHERE url="欲しいURL"
```

上記のリクエストには空白があり、Javascriptの`encodeURIComponent`メソッドを使います。このメソッドでは、文章をURL用の形に変換し、ブラウザーが間違いしないように。

YQLを使うスクリプトは別のファイルで開発しましょう。`js`フォルダーの中で`yqlApi.js`ファイルを追加しましょう。あと、`index.html`の`head`にも追加します。

ダウンロードしたいURLをYQLフォーマットに変換する関数を新しいファイルに入れます。

```javascript
function getYqlRssUrl(url) {
    var yql_url = 'https://query.yahooapis.com/v1/public/yql?q='
        + encodeURIComponent('select * from feednormalizer where url="' + url + '"')
        + '&format=xml';
    return yql_url;
}
```

`feed.js`の`downloadFeed`メソッドに変更します：

```javascript
function downloadFeed(url) {

    console.log('-- ダウンロード: ' + url);

    var yql_url = 'https://query.yahooapis.com/v1/public/yql?q='
        + encodeURIComponent('select * from feednormalizer where url="' + url + '"')
        + '&format=xml';

    $.ajax({
        url: yql_url,
        type: 'GET',
        dataType: 'xml',

        success: function() {
            console.log('-- ダウンロードを成功しました。');
        },

        error: function() {
            console.log('-- ダウンロードを失敗しました。');
        }
    });
}
```

ブラウザーでページを更新し、ダウンロードの成功を確認します。

<img src="https://raw.githubusercontent.com/wiki/paulbarre/RssReader/images/Download with YQL.png" width="500px">