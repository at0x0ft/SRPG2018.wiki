## 概要
Fungus紹介サイトの多くは、動かしながら読むにはとても便利なサイト。
しかし、画像がふんだん過ぎるために、後で読み返すときが大変。
そこで、自分流にまとめていきたい。

Fungus初見さんは、参考サイトのうちどれか面白そうなものを実際に手を動かすのがよさそう。
僕は1つ目のみ手を動かして、他は目を通すだけでした。

## 各オブジェクトのざっくりした意味
どれも、Tools > Fungus > Createから作成可能。
hierarchy上に残る。

### Flowchart
- キノコが生えてるオブジェクトとして出現する。
- ダブルクリックすると、Scene/Game画面などと同様に、Flowchart画面が出てきて、色々出来る。
- 全体の処理の流れを記述する場所。
- シーンファイルと同一視出来そう。

### View
- 主に背景画像を動かすのに使用する。
- Unity的には、メインカメラの位置を操作している挙動らしい。
- 詳細は、FungusExamplesにあるTheHunterというサンプルがとても詳しいらしい。

### SayDialog
- ノベルゲームにおけるセリフ窓。
- 色んな所にattachして使っていく感じかも。
- 大きさを変える際は、Canvas Scalerのパラメータを変えましょう。

### MenuDialog
- ノベルゲームにおける選択肢。
- ボタンの見た目を変える場合は、子オブジェクトのOptionButtonの画像を差し替えましょう。

### Character
- ノベルにおける立ち絵画像をオブジェクトしたやつ。
- NameText、ダイアログに表示される名前
- NameColor、ダイアログに表示される名前の色
- SoundEffect、キャラクタ登場時の音
- SetSayDialog、ダイアログのUI画像を変更できるらしい
- Portraits、キャラクタ画像
- 1キャラ1オブジェクトのイメージで、画像差分を複数登録すれば、立ち絵をコロコロ動かせそう。

### Stage
- 立ち絵の表示位置、動かす場合の開始位置/終了位置情報を、オブジェクトとして表現したやつ。
- positionsに場所を登録すると、後でその場所に動いてくれるようにマクロっぽいものを組める。補間移動も可能。
- Fadeがあるので、登場/退場もやりやすい。

## 各Flowchartオブジェクトのざっくりした説明
### Block
- 何か作られてた。Flowchartにある四角いやつ。
- この中に、処理を順番に追加していく。クリックしたらその詳細がInspectorで見れる。
- スクリプトと同一視出来そう。

## 各コマンドのざっくりした説明
(Flowchartにある、コマンドを登録したい)Blockを選択 > +ボタン で作成一覧が表示できる。
登録したBlockのCommandsに出現する。

### Say
- Narrative > Sayで作成可能
- ノベルゲームにおける、クリックをしない場合に表示される一塊の台詞情報を表す。
- Story Textに文章を打ち込むと、それが表示される準備がなされる。

### Portrait
- Narrative > Portraitで作成可能
- 立ち絵の動作情報が格納できる。場所移動やフェードアウト、立ち絵切り替えなども出来そう。

### Conversation
- Narrative > Conversationで作成可能
- 難しくない処理であれば、一連の会話におけるSay/Portraitの処理を1つのコマンドで終わらせてくれる凄いやつ。
- 各行の処理はこの通り　[character] [portrait] [position] [hide] [<<< | >>>]: [Dialogue text]
- 詳細はこちらのサイトを参考のこと　[Fungus: Conversation system](http://fungusdocs.snozbot.com/conversation_system.html)

### Fade To View
- Camera > Fade To Viewで作成可能。
- 画面をフェードアウトさせて、カメラにViewを表示させる演出が可能。

### Move To View
- Camera > Move To Viewで作成可能。
- カメラを指定したViewに移動させる演出が可能。

### Call
- Flow > Call で作成可能。
- 別のフローチャート,もしくは別のブロックに処理を移動させることが可能。
- Flowchart上での矢印は大体これ。
- CallMode-Stopだと、処理が移ったときに現ブロックの処理が止まるらしい。逆に言うと、止まらない選択肢があるということなので、コルーチンみたいなことが出来そう。

## 具体的な処理方法
### 会話処理の開始方法の設定
- 開始させたいBlock(in Flowchart)'s Inspector > Execute On Event
- 必要に応じてボタンなどのオブジェクトを登録すればOK(scriptからでも動かせるらしい)。


### 関数処理の呼び出し
- 終了させたいBlock(in Flowchart)'s Inspector > +ボタン > scripting > Invoke Method
- Object > Component > Methodの順で選択して、動かしたいmethodを選択すれば、勝手に動いてくれる。

### 背景画像の設定
Project viewから、画像をhierarchyにD&Dで終了。

## 参考サイト
- [【Unity】ゲームのちょっとした会話場面にFungusを使ってみる](https://coffee-ryo.hatenablog.com/entry/2018/07/11/224312)
- [Fungusの紹介と使い方](http://kto.hateblo.jp/?page=1519813064)
- [Unityの使い方をメモしていくブログ](https://unity-memo.com/categories/Fungus/)