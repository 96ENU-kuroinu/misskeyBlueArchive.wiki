# プラグイン集
## チャンネル外のノートをチャンネル内にリノートするやつ
+ [元ノート](https://misskey.io/notes/9h1tq1txd7)(使い方などはこちらを参照)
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