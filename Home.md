### プロジェクトの作成

・Xcode6起動

![test](wiki/images/myfirstapp/1.start_xcode6.png)

![start xcode6](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/1.start_xcode6.png)

・「Create a new Xcode project」クリック

![create a new xcode project](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/2.create_a_new_project.png)

・アプリのテンプレートを選択。今回は「Single View Application」

![choose template](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/3.choose_template.png)

・アプリの設定

![choose option](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/4.choose_option.png)

|設定項目|今回の設定値|備考|
|---|---|---|
|Product Name|MyFisrstApp|任意|
|Organization Name|jollyjoester|任意（入力しなくてもOK）|
|Organization Identifier|com.jollyjoester|任意|
|Bundle Identifier|-|大事な値（Organization Identifier + Product Name）|
|Language|Swift|Swift/Objective-C|
|Device|iPhone|iPhone/iPad/Universal|
|Use Core Data|-|チェックするとCore Dataを使うためのテンプレートソースが追加される|

・プロジェクト完成

![project created](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/5.project_created.png)

### Xcode6について
・Xcode6の画面構成（各エリアの表示非表示は右上のボタンで行える）

| エリア名 | 機能 |
|-----------|------------|
| ナビゲーターエリア | 編集するファイルの選択 |
| エディターエリア | ソースなどの編集 |
| デバッガーエリア | ログなどの表示 |
| インスペクターエリア | UI部品などの設定 |
| ライブラリーエリア | 画像素材やUI部品の選択 |

・シミュレータは左上のボタンで起動できる

### UI作成

###### 画像の配置

・画像素材のダウンロード（ブラウザから画像を保存する）

![project created](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/shibao.png)

・画像素材をDrag&Dropでimport

![add image](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/6.add_image.png)

・Choose options〜画面で「Copy items if needed」にチェック

![adding file option](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/7.adding_file_option.png)

・Storyboardを表示する

![storyboard](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/8.storyboard.png)

・「Media Library」（ライブラリエリアの一番右のタブ）に先ほどimportした画像があるのでStoryboardにDrag&Drop

![add image](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/9.add_image.png)

・制約を追加して画像を画面の真ん中に表示  
今回追加する制約はStoryboard画面右下のAlignから追加できる

![add constraint to image](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/10.add_constraint.png)

|制約|設定値|
|---|---|
|Horizontal Center in Container|0|
|Vertical Center in Container|0|

###### Labelの配置

・「Object Library」（ライブラリエリアの右から２番目のタブ）を選択。右下の検索欄に「label」と入力。出てきた「Label」をDrag&DropでStoryboardに追加

![add label](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/11.add_label.png)

・「Label」のプロパティを設定。「Attributes inspector」（インスペクターエリアの右から３番目のタブ）を選択して「Text」、「Font」などを設定

・制約を追加して「Label」を画面中央から一定の場所に配置  
追加する制約の種類は画像と同じ、設定値は下記を参照

![add constraint to label](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/12.add_constraint_to_label.png)

|制約|設定値|
|---|---|
|Horizontal Center in Container|Use Current Canvas Value|
|Vertical Center in Container|Use Current Canvas Value|

###### Buttonの配置  
（Labelの場合とほぼ同じ手順）

・「Object Library」（ライブラリエリアの右から２番目のタブ）を選択。右下の検索欄に「Button」と入力。出てきた「Button」をDrag&DropでStoryboardに追加

![add button](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/13.add_button.png)

・「Button」のプロパティを設定。「Attributes inspector」（インスペクターエリアの右から３番目のタブ）を選択して「Text」、「Font」「Color」などを設定

![add constraint to button](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/14.add_constraint_to_button.png)

・制約を追加して「Button」を画面中央から一定の場所に配置  
追加する制約の種類は画像と同じ、設定値は下記を参照

|制約|設定値|
|---|---|
|Horizontal Center in Container|Use Current Canvas Value|
|Vertical Center in Container|Use Current Canvas Value|

### 機能実装

最初は「Label」を非表示にしておき、Buttonが押されたら表示されるようにする。

###### 「Label」を初期状態で非表示にする

・Assistant editorを表示

![open assistant editor](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/15.open_assistant_editor.png)

・Storyboardとソースコードのひも付け  
「Label」を選択した状態で「control」ボタンを押しながら「ViewController.swift」のソースにDrag&Drop（コードが自動生成される）

![connect label to viewcontroller](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/16.connect_label_to_viewcontroller.png)

・「Connection」を「Outlet」に、「Name」を「label」（適宜）に設定する

![name label instance](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/17.name_label_instance.png)

・「Label」を非表示にする  
（今回は画面が表示されるときに実行されるメソッド「viewDidLoad」に実装する）

```swift
override func viewDidLoad() {
    super.viewDidLoad()
    
    //この１行を追加
    label.hidden = true
        
}
```

###### 「Button」を押したら「Label」を表示する

・Storyboardとソースコードのひも付け  
「Button」を選択した状態で「control」ボタンを押しながら
「ViewController.swift」のソースにDrag&Drop（コードが自動生成される）

![connect button to viewcontroller](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/18.connect_button_to_viewcontroller.png)

・「Connection」を「Action」に、「Name」を「pushedButton」（適宜）に設定する

![name button action](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/19.name_button_action.png)

・「Button」を押したら「Label」を非表示にする  
（「Button」を押したときに実行されるメソッド「pushedButton」に実装する）

```swift
@IBAction func pushedButton(sender: UIButton) {
        
	//この１行を追加
    label.hidden = false
        
}
```

・「Button」が繰り返し押されたときに対応する

```swift
@IBAction func pushedButton(sender: UIButton) {
        
	//下記５行に変更
    if label.hidden == true {

        label.hidden = false

    } else {

        label.hidden = true

    }
        
}
```

### 完成！

![complete](https://github.com/jollyjoester/SwiftTrial/wiki/images/myfirstapp/20.complete.png)