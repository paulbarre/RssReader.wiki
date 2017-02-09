# 一覧の開発

フィードの取得ができましたので、フィードにある情報を表示します。

## XMLから情報取得

取得したデータはXMLのフォーマットであり、下のストラクチャーになります。

```xml
<query>
    <results>
        <item>
            <title>情報のタイトル</title>
            <description>情報の内容</description>
            <link>情報のURL</link>
        </item>
        <item>
            <title>情報のタイトル</title>
            <description>情報の内容</description>
            <link>情報のURL</link>
        </item>
        
        ...
    </results>
</query>
```

具体的には、各`item`タグは表示したい情報になります。

`feed.js`の`downloadFeed`にあるAjaxリクエストが成功すると、`displayFeedResults`という新しいメソッドを呼んで、同ファイルに開発します。

```javascript
function downloadFeed(url) {

    ...

    $.ajax({
        url: yql_url,
        type: 'GET',
        dataType: 'xml',

        success: function(xmlData) {
            console.log('-- ダウンロードを成功しました。');

            displayFeedResults(xmlData);
        },

        error: function() {
            console.log('-- ダウンロードを失敗しました。');
        }
    });
}

function displayFeedResults(xmlData) {

    // ここはフィードの結果をページに表示する
}
```

取り敢えず、各`item`タグにアクセスしたいです。

```javascript
function displayFeedResults(xmlData) {

    var items = $(xmlData).find('item');
    items.each(function(n) {

        // 各itemの情報を表示する
    });
}
```

`.find(item)`ではXMLの中で`item`タグを検索できます。いくつかのアイテムがあるのは全く知りませんので、jQueryの`each`関数でアイテム数を気にせず各アイテムにアクセスができます。

`each`の中に開発する`function`はコールバックと言います。各アイテムにこのコールバックが呼ばれています。中ではアイテムにアクセスするため、`$(this)`を利用します。

```javascript
function displayFeedResults(xmlData) {

    var items = $(xmlData).find('item');
    items.each(function(n) {

        var title = $(this).find('title').text();
        var description = $(this).find('description').text();
        var link = $(this).find('link').text();

        console.log('item ' + n);
        console.log(title);
        console.log(description);
        console.log(link);
    });
}
```

アイテムはXMLのオブジェクトですので、また`find`を利用し、中にあるタイトル及び説明を取得できます。

あとは、`n`はアイテム番号になります。

ブラウザーで確認します。

<img src="https://raw.githubusercontent.com/wiki/paulbarre/RssReader/images/XML parse.png" width="500px">

## HTML

コンソールログで表示しましたが、これよりページに表示したいですね。

`displayFeedResults`を編集して、HTMLを作ります。[前のレッスン](https://github.com/paulbarre/RssReader/wiki/Lesson-04#%E4%B8%80%E8%A6%A7)を参考して、各アイテムのHTMLはこの通りに開発します：

```html
<article>
    <h3>タイトル</h3>
    <p>内容</p>
    <a href="リンク">See</a>
    <button>登録</button>
</article>
```

```javascript
items.each(function(n) {

    var title = $(this).find('title').text();
    var description = $(this).find('description').text();
    var link = $(this).find('link').text();

    var html =
        '<article>' +
        '<h3>' + title + '</h3>' +
        '<p>' + description + '</p>' +
        '<a href="' + link + ' target="_blank"">See</a>' +
        '<button>登録</button>' +
        '</article>';
});
```

アイテムのHTMLを作りましたが、ちょっと`index.html`を片付けしないといけません。

```html
<section>
    <header>
        <h2>一覧</h2>
    </header>

    <div id="feed-articles"></div>
</section>
```

前にあったダミーのところに`<div id="feed-articles"></div>`を予備して、この`div`タグの下にフィード情報を入れます。

```javascript
items.each(function(n) {

    ...

    var html = ...;
    
    $('#feed-articles').append(html);
});
```

ブラウザーでページを更新し、表示を確認します。

<img src="https://raw.githubusercontent.com/wiki/paulbarre/RssReader/images/Feed results.png" width="500px">