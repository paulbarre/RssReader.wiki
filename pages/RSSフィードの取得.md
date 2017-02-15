# jQueryを設定する

`head` のところにjQueryの[CDN](https://ja.wikipedia.org/wiki/%E3%82%B3%E3%83%B3%E3%83%86%E3%83%B3%E3%83%84%E3%83%87%E3%83%AA%E3%83%90%E3%83%AA%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF)リンクを追加します。

```html
<head>
    ...
    
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.1.1/jquery.min.js"></script>
</head>
```

# スクリプトの準備

`js`のフォルダーの中で、`main.js`ファイルを作成します。

このスクリプトではページを読み込む時のソースコードを開発します。

ページのDOMが準備した次第にスクリプトを実行するため下記の関数を書きます。

```javascript
$(document).ready(function () {
    // ...
});
```

同フォルダーで`api.js`ファイルを作成します。このファイルではフィード用の関数を開発します。

フィードをダウンロードするための関数を追加します。

```javascript
function download(url) {
    // ...
}
```

プロジェクトにスクリプトを追加しましたので、`index.html`に追加します。

```html
<head>
    ...
    
    <script src="js/main.js"></script>
    <script src="js/api.js"></script>
</head>
```

# フィード取得

まだフィードの気に入りを開発していませんので、ダミーとしてはてなフィードを使います。

`main.js`でフィードダウンロードをする関数を呼びます。

```javascript
$(document).ready(function () {
    var feed_url = 'http://feeds.feedburner.com/hatena/b/hotentry';
    
    download(feed_url);
});
```

フィードをダウンロードするため、Ajaxのリクエストを使います。`api.js`の`download`関数にjQueryの`ajax`メソッドを準備します。

```javascript
function download(url) {

    console.log('-- ダウンロード: ' + url);

    $.ajax({
        url: url,
        type: 'GET',
        dataType: 'xml',

        success: function(xmlData) {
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

# CORS（Cross-Origin Resource Sharing）

発生するエラーを下の画像でまとめます。

<img src="https://raw.githubusercontent.com/wiki/paulbarre/RssReader/images/CORS.png" width="600px">

ブラウザーに見えるページのオリジンはローカルのRssReaderフォルダーです。ただし、ajaxリクエストのリンク先ははてなさんのウエブサイトになっております。

ブラウザーがAjaxのリンク先とページのオリジンを確認します。リンク先のサーバではオリジンの許可があれば、Ajaxリクエストを通常に実行します。許可がなければCORSエラーを出し、Ajaxリクエストを断ります。

もちろん、はてなさんのサーバにこちらのローカルを存在していないので、こちらからのリクエストを許可していません。

対応は一つがあり、直接オリジンからはてなさんのページをダウンロードする方法です。オリジンがダウンロードしたら、こちらのブラウザーに転送してもらえます。そのため、ローカルサーバの開発が必要になります。

このチュートリアルの目的にはサーバ開発ではありませんので、代わりに無料のサービスを利用します。

# Yahooさんのサービス

YahooさんのRSS取得のサービスを使います。

<img src="https://raw.githubusercontent.com/wiki/paulbarre/RssReader/images/YQL_system.png" width="600px">

1. AjaxのリクエストをYahooさんのサービスに送信します
1. YahooさんがRSSフィードをダウンロードします
1. Yahooさんがこちらにフィードを転送します

Yahooさんに欲しいフィードを伝えるため、YQL（Yahoo Query Language）を使います。

YQLはデータベースのSQL（Structured Query Language）をベースにしています。今回はSQLの説明をしませんので、シンプルに使いましょう。

YQLのリンクはこの形で書きます：

`https://query.yahooapis.com/v1/public/yql?q= + [YQL（SQLベース）リクエスト] + &format=[json又はxml、ダウンロードの結果のフォーマットです]`

フィードの全体のページが欲しいですから、YQLのリクエストはこちらにします：

```sql
SELECT * FROM feednormalizer WHERE url="欲しいURL"
```

上記のリクエストには空白があり、Javascriptの`encodeURIComponent`メソッドを使います。このメソッドでは、文章をURL用の形に変換します。

`api.js`ファイルに`getYqlRssUrl`メソッドを開発します。

```javascript
function getYqlRssUrl(url) {
    var yql_url = 'https://query.yahooapis.com/v1/public/yql?q='
        + encodeURIComponent('select * from feednormalizer where url="' + url + '"')
        + '&format=xml';
    return yql_url;
}
```

`api.js`の`download`メソッドに変更します：

```javascript
function download(url) {

    console.log('-- ダウンロード: ' + url);

    $.ajax({
        url: getYqlRssUrl(url),
        type: 'GET',
        dataType: 'xml',

        success: function(xmlData) {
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