# プラグイン集
+ プラグインのインストール方法については[こちら](how2InstallPlugins)を参照してください。
## チャンネル外のノートをチャンネル内にリノートするやつ

似たような機能があると思うので、それぞれ掲載元の使い方を確認して自分にあったプラグインを導入してください。

### 1
+ [元ノート](https://misskey.io/notes/9h1tq1txd7)(使い方などはこちらを参照)

<details>
<summary>コードを見る</summary><div>

```js
/// @ 0.12.4
### {
name: "ioアートお絵描き部"
version: "1.0.0"
author: "futchitwo"
description: "リノートします"
permissions: ["write:notes"]
config: null
}

var CHANNEL_NAME = "ioアートお絵描き部"
var CHANNEL_ID = "9gw79byxya"

@renoteToChannel(note){
Mk:api("notes/create" { channelId: CHANNEL_ID renoteId: note.id })
Mk:dialog("" `{CHANNEL_NAME}にリノートしました`)
note
}

Plugin:register_note_action(`{CHANNEL_NAME}にリノート` renoteToChannel)
```

</div></details>

### 2
+ [元リポジトリ](https://github.com/hi97/Misskey-Plugins/blob/master/plugins/renote_to_channels.is)(ソースの転載許可いただいています)

<details>
<summary>コードを見る</summary><div>

```js
/// @ 0.13.3
### {
  name: "フォロー中またはお気に入りのチャンネルにRenote",
  version: "1.0",
  author: "hi97",
  description: "選んだチャンネルにRenote",
  permissions: ["write:notes", "read:channels"],
  config: null
}

let LIMIT = 100
let followedChannels = Mk:api("channels/followed", {limit: LIMIT})
let myFavoritesChannels = Mk:api("channels/my-favorites", {limit: LIMIT})
let channels = followedChannels.concat(myFavoritesChannels)
each (let channel, channels) {
  let CHANNEL_ID = channel.id
  let CHANNEL_NAME = channel.name
  Plugin:register_note_action(`Renote to {CHANNEL_NAME}`, @(note) {
    Mk:api("notes/create", { channelId: CHANNEL_ID, renoteId: note.id })
    Mk:dialog("", `Renoted to {CHANNEL_NAME}`, "success")
    note
  })
}
```

</div></details>

### 3

+ [元ノート](https://misskey.io/notes/9byd9ossey)(使い方などはこちらを参照)

<details>
<summary>コードを見る</summary><div>

```js
/// @ 0.12.4
### {
  name: "チャンネルにリノート"
  version: "1.0"
  author: "BcS114"
  description: "選んだチャンネルにリノートします"
  permissions: ["write:notes","read:channels"]
  config: null
}

var channels = Mk:api("channels/followed" {})
each (let channel, channels) {
  let CHANNEL_ID = channel.id
  let CHANNEL_NAME = channel.name
  Plugin:register_note_action(`{CHANNEL_NAME}にリノート` @(note){
    Mk:api("notes/create" { channelId: CHANNEL_ID renoteId: note.id })
    Mk:dialog("" `{CHANNEL_NAME}にリノートしました`)
    note
  })
}
```

</div></details>

### 4
+ [元ノート](https://misskey.io/notes/9dp7idvvqm)(使い方などはこちらを参照)

<details>
<summary>コードを見る</summary><div>

```js
/// @ 0.12.4
### {
  name: "お気に入りチャンネルにリノート"
  version: "1.0"
  author: "__sliver"
  description: "favoriteチャンネルにRN"
  permissions: ["write:notes","read:channels"]
  config: null
}

var channels = Mk:api("channels/my-favorites" {limit: 20})
each (let channel, channels) {
  let CHANNEL_ID = channel.id
  let CHANNEL_NAME = channel.name
  Plugin:register_note_action(`RN to ☆{CHANNEL_NAME}` @(note){
    Mk:api("notes/create" { channelId: CHANNEL_ID renoteId: note.id })
    Mk:dialog("" `{CHANNEL_NAME}にリノートしました`)
    note
  })
}
```

</div></details>

## おさわりタイマー
+ [元ノート](https://misskey.io/notes/9i88jffjxp)(使い方などはこちらを参照)

<details>
<summary>コードを見る</summary><div>

```js
// 0.12.4
let cafe_ct = 3600 * 3 * 1000
let stop_fn = @(){}

@nimoji(s){
  if (s.len == 1) `0{s}`
  else s
}

@from4to16(n){
  n < 16 && n >= 4
}

@cafetime(){
  Mk:save("blueTimer_cafe_hour" Date:hour())
  let hour = Mk:load("blueTimer_cafe_hour")
  if ((hour < 16) && (hour >= 13)) return "16:00"
  elif ((hour < 4) && (hour >= 1)) return "04:00"
  else return `{nimoji(((hour + 3) % 24).to_str())}:{nimoji(Date:minute().to_str())}`
}

@cafe(){
  Mk:save("blueTimer_cafe_touch_bool" !Mk:load("blueTimer_cafe_touch_bool"))
  let cafe_touch_bool = Mk:load("blueTimer_cafe_touch_bool")
  if (cafe_touch_bool) {
    let ct = cafetime()
    Mk:save("blueTimer_cafe_touch" `つぎは{ct}`)
    Mk:save("blueTimer_cafe" Date:now() + cafe_ct)
    stop_fn = Async:timeout(cafe_ct @(){
      if (Mk:load("blueTimer_cafe_touch_bool")) {
        Mk:dialog("生徒が待ってます！" "カフェへ :lets_go__iiiiiiiii:" "success")
        cafe()
      }
    })
  } else {
    stop_fn()
  }
  Ui:get("result").update({text: Mk:load("blueTimer_cafe_touch")})
  Ui:get("container1").update({hidden: cafe_touch_bool})
  Ui:get("container2").update({hidden: !cafe_touch_bool})
}

@render(){
  let bool = Mk:load("blueTimer_cafe_touch_bool")
  Ui:render([
    Ui:C:container({
      children: [
        Ui:C:mfm({text: ":_o::_sa::_wa::_ri: タイマー" size: 1.3 bold: true } "title")
        Ui:C:button({text: "おさわり完了！" onClick: cafe rounded: true disabled: false size: 1.2} "cafe_button")
      ]
      align: 'center' bgColor: '#0c1210' fgColor: '#dee7e4' font: 'Hiragino Maru Gothic Pro,BIZ UDGothic,Roboto,HelveticaNeue,Arial,sans-serif' borderWidth: 15 borderColor: '#fff' padding: 5 rounded: true hidden: bool} "container1")
    Ui:C:container({
      children: [
        Ui:C:mfm({text: ":_o::_sa::_wa::_ri: タイマー" size: 1.3 bold: true } "title")
        Ui:C:mfm({text: Mk:load("blueTimer_cafe_touch") size: 1.3} "result")
        Ui:C:button({text: "キャンセル" onClick: cafe rounded: true disabled: false} "reset_button")
      ]
      align: 'center' bgColor: '#0c1210' fgColor: '#dee7e4' font: 'Hiragino Maru Gothic Pro,BIZ UDGothic,Roboto,HelveticaNeue,Arial,sans-serif' borderWidth: 15 borderColor: '#fff' padding: 5 rounded: true hidden: !bool} "container2")
  ])
}

@init(){
  if (Mk:load("blueTimer_init") == null) {
    Mk:save("blueTimer_init" true)
    Mk:save("blueTimer_cafe" Date:now())
    Mk:save("blueTimer_cafe_touch" "カフェタッチ可能！")
    Mk:save("blueTimer_cafe_touch_bool" false)
  }
  if Mk:load("blueTimer_cafe_touch_bool") {
    let time = Mk:load("blueTimer_cafe") - Date:now()
    stop_fn = Async:timeout(time @(){
      if (Mk:load("blueTimer_cafe_touch_bool")) {
        Mk:dialog("生徒が待ってます！" "カフェへ :lets_go__iiiiiiiii:" "success")
        cafe()
      }
    })
  }
  render()
}
init()
```

</div></details>

## ひらがなをデコ文字にする

+ [元ノート](https://misskey.io/notes/9byse6wgx0)(使い方などはこちらを参照)

<details>
<summary>コードを見る</summary><div>

```js
/// @ 0.12.4
### {
    name: "ひらがなデコ文字化"
    version: "0.1.0"
    author: "tkg"
    description: "全角の（）～ー、。？！もいける"
    permissons: ["write:notes"]
}

let dict = {
    column: {
        k: "かきくけこ",
        s: "さすせそ",
        shi: "し",
        t: "たちてと",
        tsu: "つ",
        n: "なにぬねのん",
        h: "はひへほ",
        fu: "ふ",
        m: "まみむめも",
        y: "やゆよ",
        r: "らりるれろ",
        w: "わを",
        l: "ぁぃぅぇぉ",
        ly: "ゃゅょ",
        ltsu: "っ",
        g: "がぎぐげご",
        z: "ざじずぜぞ",
        d: "だぢづでど",
        b: "ばびぶべぼ",
        p: "ぱぴぷぺぽ",
        kkb: "（",
        kka: "）",
        ten: "、，",
        maru: "。．",
        prolong: "ー",
        wave: "～",
        question_mark: "？",
        exclamation_mark: "！",

    },
    row: {
        a: "あかさたなはまやらわぁゃがざだばぱ",
        i: "いきちにひみりぃぎじぢびぴ",
        u: "うくすぬむゆるぅゅぐずづぶぷ",
        e: "えけせてねへめれぇげぜでべぺ",
        o: "おこそとのほもよろをぉょごぞどぼぽ"
    }

}

@Transform(s){
    var vowel = ""
    var constant = ""

    let column = dict.column
    let row = dict.row

    Obj:keys(column).map(@(v){
        if (Obj:get(column, v).incl(s)) {
            vowel = v
        }
    })

    Obj:keys(row).map(@(c){
        if (Obj:get(row, c).incl(s)) {
            constant = c
        }
    })

    if (vowel != "" || constant != "") {
        [":_", vowel, constant, ":"].join()
    } else {
        s
    }
}


@Check(note, update){
    let arr = note.text.split("")
    let txt = arr.map(Transform).join()
    update("text", txt)
}

Plugin:register_post_form_action("ﾃﾞｺﾓｼﾞ" Check)
```

</div></details>