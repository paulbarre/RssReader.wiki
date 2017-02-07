# ページのレイアウト

Javascriptで開発する前に、このレッスンではHTMLを使ってページのレイアウトを準備します。

1. ヘッダー
2. メニュー（気に入りとブックマーク）
3. 一覧
4. フィルター

最初は新規のHTMLを開いて、下記のベースを開発します。
```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <title>Rss Reader</title>
</head>
<body>

</body>
</html>
```

## ヘッダー

ページのヘッダーをシンプルに開発し、ページのタイトルだけを書きましょう。

```html
<body>
    <header>
        <h1>RSS Reader</h1>
    </header>
</body>
```

## メニュー

まだCSSを付けないので、上下のレイアウトになりますが、一応メニューをasideのタグで開発しましょう。
Javascriptはまだ入れないので、ダミーな情報を入れます（feed1、link1）。

```html
<body>
	...

	<section>
        <h2>メニュー</h2>
        <article>
            <h3>気に入り</h3>
            <ul>
                <li>フィード1<button>ダウンロード</button></li>
            </ul>
        </article>

        <article>
            <h3>ブックマーク</h3>
            <ul>
                <li><a href="" target="_blank">ブックマーク1</a></li>
            </ul>
        </article>
    </section>
</body>
```

## 一覧

フィードをダウンロードする際に、ダウンロードした更新情報を表示します。また、まだダウンロードエンジンを開発していないので、ダミーな情報を開発入れます。

各情報のタイトルと説明を表示し、当ページへのリンクとブックマークに登録できるボタンを開発します。

```html
<body>
	...

    <section>
        <h2>一覧</h2>

        <article>
            <h3>情報1</h3>
            <p>内容1</p>
            <a href="">もっと見る</a>
            <button>登録</button>
        </article>

        <article>
            <h3>情報2</h3>
            <p>内容2</p>
            <a href="">もっと見る</a>
            <button>登録</button>
        </article>
    </section>
</body>
```

## フィールタ

以上の一覧に書いてある内容の中で言葉を検索できるコンポーネントを開発します。

```html
<body>
	...

	<section>
        <input type="text" placeholder="検索する...">
    </section>
</body>
```

## レイアウトを確認します

好きなブラウズで作ったページを開き、下の結果を確認する。

<img src="https://raw.githubusercontent.com/wiki/paulbarre/RssReader/images/Page layout.png" width="500px">