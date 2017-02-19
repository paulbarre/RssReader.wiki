# jQueryを設定する

`head` の箇所にjQueryの[CDN](https://ja.wikipedia.org/wiki/%E3%82%B3%E3%83%B3%E3%83%86%E3%83%B3%E3%83%84%E3%83%87%E3%83%AA%E3%83%90%E3%83%AA%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF)リンクを追加します。

```html
<head>
    ...
    
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.1.1/jquery.min.js"></script>
</head>
```

# スクリプトの準備

`js`のフォルダー配下に、`main.js`ファイルを作成します。

このスクリプトではページを読み込む際の処理を実装します。

ページのロードが完了したタイミングでスクリプトを実行するために下記の関数を記述します。

```javascript
$(document).ready(function () {
    // ...
});
```

同フォルダーで`api.js`ファイルを作成します。このファイルにはフィード用の関数を実装します。

フィードをダウンロードするための関数を追加してください。

```javascript
function download(url) {
    // ...
}
```

`index.html`に実装したJavaScriptのファイルを読み込ませます。

```html
<head>
    ...
    
    <script src="js/main.js"></script>
    <script src="js/api.js"></script>
</head>
```

# フィード取得

まだフィードのお気に入り機能を開発していないので、一旦ダミーとしてはてなが提供しているRSSフィードを設定します。

`main.js`でフィードをダウンロードするための関数を呼び出します。

```javascript
$(document).ready(function () {
    var feed_url = 'http://feeds.feedburner.com/hatena/b/hotentry';
    
    download(feed_url);
});
```

フィードをダウンロードするため、Ajaxのリクエストを使います。`api.js`の`download`関数でjQueryの`ajax`メソッドを呼び出します。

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

動作を確認するため、`console.log`を使って、結果を確認してください。

ブラウザのデバッグツールを開いたままで、ページをリフレッシュすると下記の画像のようにエラーが発生するはずです。

<img src="https://raw.githubusercontent.com/wiki/paulbarre/RssReader/images/CORS error.png" width="500px">

# CORS（Cross-Origin Resource Sharing）

発生するエラーは下記のようなものになるはずです。

<img src="https://raw.githubusercontent.com/wiki/paulbarre/RssReader/images/CORS.png" width="600px">

ブラウザーのページのオリジンはローカルのRssReaderフォルダーですが、ajaxリクエストのリンク先は株式会社はてなのウェブサイトになっています。

ブラウザーがAjaxのリンク先とページのオリジンを確認し、リンク先のサーバでオリジンの許可があれば、Ajaxリクエストを通常に実行します。許可がなければCORSエラーを出し、Ajaxリクエストを拒否します。

この問題に対応する方法の一つとして、直接オリジンからページをダウンロードする方法があります。オリジンからダウンロードを行い、ブラウザーに転送できますが、そのためにはサーバの構築が必要になります。

今回のチュートリアルではサーバの構築は行わないので、代わりに無料のサービスを利用します。

# Yahooのサービス

Yahooが提供しているRSS取得のためのサービスを使います。

<img src="https://raw.githubusercontent.com/wiki/paulbarre/RssReader/images/YQL_system.png" width="600px">

1. AjaxのリクエストをYahooのサービスに送信します
1. サービスがRSSフィードをダウンロードします
1. ダウンロードしたRSSフィードをレスポンスとして返します

必要なフィードを取得するために、YQL（Yahoo Query Language）を使います。

YQLはデータベースのSQL（Structured Query Language）をベースにしています。

YQLのリンクはこの形式で書いてください：

`https://query.yahooapis.com/v1/public/yql?q= + [YQL（SQLベース）リクエスト] + &format=[json又はxml、ダウンロードの結果のフォーマットです]`

フィードの全体のページが必要なので、下記のようにYQLを記述してください。

```sql
SELECT * FROM feednormalizer WHERE url="欲しいURL"
```

上記のリクエストには空白があるため、JavaScriptの`encodeURIComponent`メソッドを使ってエンコードしてください。このメソッドは文字列をURL用の形式に変換してくれます。

`api.js`ファイルに`getYqlRssUrl`メソッドを追加します。

```javascript
function getYqlRssUrl(url) {
    var yql_url = 'https://query.yahooapis.com/v1/public/yql?q='
        + encodeURIComponent('select * from feednormalizer where url="' + url + '"')
        + '&format=xml';
    return yql_url;
}
```

`api.js`の`download`メソッドを変更します：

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

ブラウザーでページを更新し、ダウンロードの結果を確認します。

<img src="https://raw.githubusercontent.com/wiki/paulbarre/RssReader/images/Download with YQL.png" width="500px">