# 概要
Fungusを触りながら、今後使えそうな形に情報をまとめていきます。

最初は、サイトを要約する形で情報をまとめます。

時間があったら、共通項ベースに独自に1つの解説Wikiにしていく可能性もあります。

# @coffee_ryo's introduction
## 概要
このサイトは、動かしながら読むにはとても便利なサイト。
しかし、画像がふんだん過ぎるために、後で読み返すときが大変。
そこで、自分流にまとめていきたい。

該当サイトは、[【Unity】ゲームのちょっとした会話場面にFungusを使ってみる](https://coffee-ryo.hatenablog.com/entry/2018/07/11/224312)

## 各名称のざっくりした意味
### Flowchart
- Tools > Fungus > Createから作成可能。
- キノコが生えてるオブジェクトとして、hierarchyに出現する。
- ダブルクリックすると、Scene/Game画面などと同様に、Flowchart画面が出てきて、色々出来る。
- 全体の処理の流れを記述する場所。
- シーンファイルと同一視出来そう。

### SayDialog
- Tools > Fungus > Createから作成可能。
- hierarchy上に出現する。
- ノベルゲームにおけるセリフ窓。
- 色んな所にattachして使っていく感じかも。

### Block
- 何か作られてた。Flowchartにある四角いやつ。
- この中に、処理を順番に追加していく。クリックしたらその詳細がInspectorで見れる。
- スクリプトと同一視出来そう。

### Say
- (Flowchart's Inspector) > +ボタン > Narrative > Sayで作成可能。
- Flowchart's InspectorのCommandsに出現する。
- ノベルゲームにおける、クリックをしない場合に表示される一塊の台詞情報を表す。
- Story Textに文章を打ち込むと、それが表示される準備がなされる。

### Character
- Tools > Fungusから作成可能。
- hierarchyに存在する。
- ノベルにおける立ち絵画像をオブジェクトしたやつ。
- NameText、キャラクタ名
- SetSayDialog、関連する会話ダイアログ
- Portraits、キャラクタ画像
- 1キャラ1オブジェクトのイメージで、画像差分を複数登録すれば、立ち絵をコロコロ動かせそう。

### Stage
- Tools > Fungusから作成可能
- 作成するとhierarchyに出てくるやつ。
- 立ち絵の内、位置情報を、オブジェクトとして表現したやつ。
- positionsに場所を登録すると、後でその場所に動いてくれるようにマクロっぽいものを組める。補間移動も可能。
- Fadeがあるので、登場/退場もやりやすい。

### Portrait
- (Flowchart's Inspector) > +ボタン > Narrative > Portraitで作成可能。
- 作成すると、Flowchart's Inspectorのcommandsに登録される。
- 立ち絵の動作情報が格納できる。場所移動やフェードアウト、立ち絵切り替えなども出来そう。

## 具体的な処理方法
### 会話処理の開始方法の設定
- 開始させたいBlock(in Flowchart)'s Inspector > Execute On Event
- 必要に応じてボタンなどのオブジェクトを登録すればOK(scriptからでも動かせるらしい)。

### (会話中や会話終了時などにおける)関数処理の呼び出し
- 終了させたいBlock(in Flowchart)'s Inspector > +ボタン > scripting > Invoke Method
- Object > Component > Methodの順で選択して、動かしたいmethodを選択すれば、勝手に動いてくれる。