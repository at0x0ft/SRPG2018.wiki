## 概要
introductionは、個々の用語やシステムの情報をまとめていた。

こちらでは、目的別に必要な情報をまとめたい。

## 注意事項
- Block's Inspectorと書いてある場合は、目的の処理をさせたいBlockをクリックしたら出てくるInspectorのことを指します。

## フロー制御系
### フローを開始させたい
- Block's Inspector > Execute On Event
- 必要に応じてボタンなどのオブジェクトを登録すればOK(scriptからでも動かせるらしい)。

### 選択肢を出して分岐させたい
- Block's Inspector > +ボタン > Narrative > Menu
- 複数登録すれば、好きに分岐できます
- Text-選択肢の名称
- TargetBlock-行先

### 別のSceneに飛ばせたい
- Block's Inspector > +ボタン > Flow > LoadScene
- StringValに打ち込んだSceneに飛びます(要,行先SceneのBuildSettingへの登録)

## 処理系
### 関数処理の呼び出し
- Block's Inspector > +ボタン > scripting > Invoke Method
- Object > Component > Methodの順で選択して、動かしたいmethodを選択すれば、勝手に動いてくれる。

## 画像系
### 背景画像の設定
Project viewから、画像をhierarchyにD&Dで終了。

### フェードインとかフェードアウトしたい
- Block's Inspector > +ボタン > Camera > FadeScreen

## バグ対処方法(経験則)
- 台詞の色がおかしい！ - Sceneをセーブして再開すると、何か上手くいきやすい
- 話者名がおかしい！ - conversation中なら、Character_hogeの文章をタイポしていることが多い。直そう
- LoadSceneで飛べない! - File>BuildSettingから、飛ぶ先のSceneを追加だけしておきましょう(Buildは不要)
- 再生ボタン押したのに動かない！ - Flowchartの中に、GameStartedを設定したBlockが無いと動きません。

## 知恵袋的方法
- デバッグしてるときに、Conversationで連打するのが面倒！ - Blockに設定したCommandsにおけるConversationのチェックボックスをOffにしましょう。