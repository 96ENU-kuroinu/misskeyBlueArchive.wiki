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