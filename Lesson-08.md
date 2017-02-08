# お気に入りの開発 2

## HTML

URLの登録と読み込みができますので、メニューにあるお気に入りのサブメニューを開発しましょう。

取り敢えず、`favorite.js`にHTMLに表示する関数を追加します。

```javascript
function displayFavorites() {
}
```

[前のレッスン](https://github.com/paulbarre/RssReader/wiki/Lesson-04#%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC)で作ったダミーのHTMLを参考して、各リンクのHTMLを作ります。

```html
<ul id="favorites-list">
    <li>フィード1<button>ダウンロード</button></li>
</ul>
```

```javascript
function displayFavorites() {
    var favorites = getFavorites();
    $.each(favorites, function (i, favorite) {

        var html = '<li>' + favorite + '</li>';
        $('#favorites-list').append(html);
    });
}
```