# お気に入りの開発

今まではてなさんのRSSを使っていますが、別のフィードをダウンロードができるよう、お気に入りにフィードを追加できるように開発します。

`js`フォルダーの下に、`index.html`の`head`にも忘れずに、`favorite.js`という新しいファイルを追加します。

## ローカルストレージ

このチュートリアルではローカルストレージを利用します。

Firefoxのデベロッパーツールで：

Chromeの場合は：

ローカルストレージでは（キー、バリュー）の形でデータを保存できます。

データの保存：
```javascript
localStorage.setItem(key, value);
```

データの取得：
```javascript
var value = localStorage.getItem(key);
```

## 保存

新しいRSSフィードを保存してみます。`favorite.js`では、下の関数を開発します。

```javascript
function storeFavorites(favorites) {
    
    var value = JSON.stringify(favorites);
    localStorage.setItem('favorites', value);
}
```

`favorites`は配列で、このメソッドでローカルストレージに全てのお気に入りなURLを保存します。

`setItem`の`value`はstringにならないといけないため、`JSON.stringify()`メソッドで配列をstringに変換します。

ユーザーがHTMLページを使って、URLを一個ずつ保存しますので、一つのURLの引数のメソッドを追加します。

```javascript
function addFavorite(url) {
    
    var favorites = [url];
    storeFavorites(favorites);
}
```

すぐに保存をテストができるため、下のHTMLを`index.html`に追加します。

```html
<article>
    <h3>気に入り</h3>

    ...

    <form id="add-favorite-form">
        <input name="add-favorite-url" type="text" placeholder="URL">
        <input name="add-favorite-btn" type="submit" value="追加">
    </form>
</article>
```

`text`の`input`には好きなURLを記入し、`追加`ボタンで保存します。

HTMLの`form`タグでは`onsubmit`のプロパティを使えますが、今回はjQueryでボタンとコールバックを開発します。

`main.js`にある関数には下のソースコードを追加します。

```javascript
$('#add-favorite-form').on('submit', function () {
    
    event.preventDefault();
});
```
追加したフォームに`id`を付けて、jQueryになると`$('#add-favorite-form')`でアクセスができます。

あとは、フォームがサブミットする際にURLを保存したいですから、`submit`のコールバックを定義します。中では`event.preventDefault()`を呼ばない場合には、フォームのアクション先に行っちゃいますので、これで何のページも呼ばれていません。

このコールバックの中で、ユーザーが入力したURLを取得します。今回は`input`の`name`でアクセスします。

```javascript
$('#add-favorite-form').on('submit', function () {
    
    event.preventDefault();
    var url = $(this).find('input[name="add-favorite-url"]').val();
});
```

`submit`のコールバックはフォームに設定していますので、中では`$(this)`がフォームのものになっております。

`find()`のメソッドで、`form`タグの下にあるタグの中で`add-favorite-url`で名前されている`input`を検索します。

あとは、`text`の`input`に入力されたテキストは`val()`のメソッドでアクセスができます。

URLの取得ができ、以上に開発した`addFavorite`関数を呼びます。

```javascript
$('#add-favorite-form').on('submit', function () {
    
    event.preventDefault();
    var url = $(this).find('input[name="add-favorite-url"]').val();
    addFavorite(url);
});
```

一旦ブラウザーでページを更新し、URLを入力してから、`追加`ボタンを押す時にローカルストレージの変更を確認します。

<img src="https://raw.githubusercontent.com/wiki/paulbarre/RssReader/images/Store favorite.png" width="800px">

## 読み込み

このままでは、１つのURLしかを保存できません。でも、複数を保存する前にデータの読み込みするの必要がありますね。

`favorite.js`には新しい関数を追加します。

```javascript
function getFavorites() {

    var value = localStorage.getItem('favorites');
    var favorites = JSON.parse(value);
    return favorites;
}
```

最初は、ローカルストレージからバリューを読み込み、stringですから配列に変換します。そのために`JSON.parse()`メソッドを利用します。

次に、`return`でお気に入りの配列を出します。

このメソッドを開発する前に、ストレージへの保存を確認しましたので、渡す`favorites`変数の中にお気に入りが入っています。

もし、まだ保存していない場合は、`localStorage.getItem`が空のストリングを渡し、`JSON.parse`が`null`のオブジェクトを渡します。

対策を開発します。

```javascript
function getFavorites() {

    ...

    if (favorites == null)
        favorites = [];
    return favorites;
}
```

気に入りの読み込みができますから、新しいURLを保存したい時、既に保存されているURLに追加します。

`addFavorite`の関数を編集し、このように開発します：

```javascript
function addFavorite(url) {

    var favorites = getFavorites();
    favorites.push(url);
    storeFavorites(favorites);
}
```

`getFavorites`でもらった配列に、`push`のメソッドで新しいURLを追加し、配列の全体を保存します。

もう一度ブラウザーでページを更新し、ローカルストレージを見ながらURLの追加ができるかのを確認します。

<img src="https://raw.githubusercontent.com/wiki/paulbarre/RssReader/images/Store favorite list.png" width="800px">