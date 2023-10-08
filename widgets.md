# ウィジェット集
## 別サイトへのイラスト投稿時の定型文出力

<details>
<summary>コードを見る</summary><div>

```js
Ui:render([
  Ui:C:postFormButton({
    text: "作品投稿" // 表示するテキスト
    primary: true; // 色を付けて強調
    rounded: true; // 角を丸く
    form: {text: `?[:pixiv:に投稿しました](){Str:lf}?[ニコニコ静画に投稿しました]()`} // 投稿フォームのデフォルト文字列
  })
])
```

</div></details>

## ノートをクリップに追加したときの定型文出力

<details>
<summary>コードを見る</summary><div>

```js
Ui:render([
  Ui:C:postFormButton({
    text: "クリップに追加" // 表示するテキスト
    primary: true; // 色を付けて強調
    rounded: true; // 角を丸く
    form: {text: `?[クリップ](/* クリップのURLを記述 */)に追加しました。`} // 投稿フォームのデフォルト文字列
  })
])
```

</div></details>

## 日付に対応してどの指名手配をやるべきか教えてくれるやつ
+ 日付を3で割って、どの指名手配をやるべきか表示します。
    + 全ての指名手配をムラなくやりたい先生におすすめ。
<details>
<summary>コードを見る</summary><div>

```js
var nowDate         = Date:second()
var mod             = 0
var showText        = ""
// 定型文
let HEADER          = ":buruaka: 今日の指名手配："
// 指名手配項目
let WANTEDS         = ["ハイウェイ", "線路", "校舎"]
// 描画間隔
let INTERVAL_SEC    = 1

@updateText(){
    nowDate = Date:day()
    showText = ""

    mod = nowDate % 3
    showText = [HEADER,WANTEDS[mod]].join()

    Ui:render([
        Ui:C:mfm({
            text: showText // 表示するテキスト
        })
    ])

    // テキスト更新
    Async:timeout(INTERVAL_SEC, @(){updateText()})
}

updateText()
```

</div></details>