# Fungus's my introduction
## 概要
Fungus紹介サイトの多くは、動かしながら読むにはとても便利なサイト。
しかし、画像がふんだん過ぎるために、後で読み返すときが大変。
そこで、自分流にまとめていきたい。

参考サイトは、[【Unity】ゲームのちょっとした会話場面にFungusを使ってみる](https://coffee-ryo.hatenablog.com/entry/2018/07/11/224312)と、[Fungusの紹介と使い方](http://kto.hateblo.jp/?page=1519813064)


## 各オブジェクトのざっくりした意味
どれも、Tools > Fungus > Createから作成可能。
hierarchy上に残る。

### Flowchart
- キノコが生えてるオブジェクトとして出現する。
- ダブルクリックすると、Scene/Game画面などと同様に、Flowchart画面が出てきて、色々出来る。
- 全体の処理の流れを記述する場所。
- シーンファイルと同一視出来そう。

### SayDialog
- ノベルゲームにおけるセリフ窓。
- 色んな所にattachして使っていく感じかも。

### Character
- ノベルにおける立ち絵画像をオブジェクトしたやつ。
- NameText、ダイアログに表示される名前
- NameColor、ダイアログに表示される名前の色
- SoundEffect、キャラクタ登場時の音
- SetSayDialog、ダイアログのUI画像を変更できるらしい
- Portraits、キャラクタ画像
- 1キャラ1オブジェクトのイメージで、画像差分を複数登録すれば、立ち絵をコロコロ動かせそう。

### Stage
- 立ち絵の内、位置情報を、オブジェクトとして表現したやつ。
- positionsに場所を登録すると、後でその場所に動いてくれるようにマクロっぽいものを組める。補間移動も可能。
- Fadeがあるので、登場/退場もやりやすい。

## 各Flowchartオブジェクトのざっくりした説明
### Block
- 何か作られてた。Flowchartにある四角いやつ。
- この中に、処理を順番に追加していく。クリックしたらその詳細がInspectorで見れる。
- スクリプトと同一視出来そう。

## 各コマンドのざっくりした説明
Flowchartにある、コマンドを登録したいBlockを選択 > +ボタン > Narrativeで作成可能。
登録したBlockのCommandsに出現する。

### Say
- ノベルゲームにおける、クリックをしない場合に表示される一塊の台詞情報を表す。
- Story Textに文章を打ち込むと、それが表示される準備がなされる。

### Portrait
- 立ち絵の動作情報が格納できる。場所移動やフェードアウト、立ち絵切り替えなども出来そう。



## 具体的な処理方法
### 会話処理の開始方法の設定
- 開始させたいBlock(in Flowchart)'s Inspector > Execute On Event
- 必要に応じてボタンなどのオブジェクトを登録すればOK(scriptからでも動かせるらしい)。


### 関数処理の呼び出し
- 終了させたいBlock(in Flowchart)'s Inspector > +ボタン > scripting > Invoke Method
- Object > Component > Methodの順で選択して、動かしたいmethodを選択すれば、勝手に動いてくれる。

### 背景画像の設定
Project viewから、画像をhierarchyにD&Dで終了。