導入に必要な実装手順（UITableView）
===================================

ViewControllerへの実装について
------------------------------

この説明内における下記ファイルは、UITableViewを表示する対象のUIViewControllerを指しています。
（このUIViewControllerにてUITableViewDataSource、UITableViewDelegateプロトコルを実装している想定）


広告準備および事前取得（prepareAd）
------------------------------------------

この処理を実行する事により、SID毎に必要な広告の事前取得および、広告表示位置のデフォルト設定を行う。
（上記デフォルト値は、サーバに初回アクセス時まで有効、初回アクセス以降は管理画面上で設定した広告表示位置が基準値となる）

表示広告種類毎に使用するメソッドを実装してください。

1行テキスト

*prepareAd(sid: String, defaultBeginIndex: Int, defaultInterval: Int)*

アイコン画像+テキスト  
*prepareAd(sid: String, defaultBeginIndex: Int, defaultInterval: Int, iconPreloading: Bool)*

メイン画像+テキスト  
*prepareAd(sid: String, defaultBeginIndex: Int, defaultInterval: Int, iconPreloading: Bool = false, imagePreloading: Bool = false)*

| 引数名            | 表示種類               | 説明                                                         |
| ----------------- | ---------------------- | ------------------------------------------------------------ |
| sid               | 共通                   | 管理画面から発行される SID を設定してください                |
| defaultBeginIndex | 共通                   | 広告の開始位置(初回、サーバから取得するまでのデフォルト値)   |
| defaultInterval   | 共通                   | 広告の表示間隔(初回、サーバから取得するまでのデフォルト値)   |
| iconPreloading    | アイコン画像＋テキスト | アイコン画像の読み込み処理タイミングについて。true：広告取得時に読み込み処理を実施する。false（デフォルト値）：広告表示時に読み込み処理を実施 |
| imagePreloading   | メイン画像＋テキスト   | メイン画像の読み込み処理タイミングについて。true：広告取得時に読み込み処理を実施する。false（デフォルト値）：広告表示時に読み込み処理を実施 |



広告用セルの登録（register）
-------------------------------------

テーブル（UITableView）に広告テンプレート（nibName / nib）を登録する

| 引数名    | reqired|説明                                                         |
| --------- | -- |------------------------------------------------------------ |
| sid       | ●|管理画面から発行される SID を設定してください                |
| tag       | ●|同一リストに対し同一 SID を設定したい場合は Tag (名称任意) を設定する必要がある<br/>（同一リスト内において sid + tagがユニークであること） |
| tableView | ●|広告を表示するUITableViewオブジェクト                        |
| nib       | ●|広告用のレイアウトのnibオブジェクト                          |
| coder     |  | 広告描画情報 |


広告を含んだデータソース元となる配列を作成（array）
----------------------------------------------------------

広告を含んだデータソース元となる配列を作成し、この配列をベースにUITableViewDataSourceの実装に対応する。
なお、リスト表示更新時の注意事項については、別項を参照のこと。

*注意）初回時にarrayで広告を含んだ配列を生成する前に、prepareAd、registerを呼び出しておくこと*

| 引数名 | 説明                                                         |
| ------ | ------------------------------------------------------------ |
| sid    | 管理画面から発行される SID を設定してください                |
| tag    | 同一リストに対し同一 SID を設定したい場合は Tag (名称任意) を設定する必要がある（同一リスト内において sid + tagがユニークであること） |
| array  | ユーザが元々用意していたデータソース元となる配列             |

広告用のレイアウトファイル作成
------------------------------

InterfaceBuilderを使用して、広告レイアウトパターン毎にxibファイルを作成する。

レイアウトパターン

-   １行テキスト

-   アイコン画像＋テキスト

-   メイン画像＋テキスト

### 各パターン毎に必要なレイアウトを作成する

下記表を参考にレイアウトを作成する

| パターン               | オブジェクト     | クラス      | タグ番号 |
| ---------------------- | ---------------- | ----------- | -------- |
| アイコン画像＋テキスト | アイコン画像     | UIImageView | 1        |
| メイン画像＋テキスト   | メイン画像       | UIImageView | 2        |
| 共通                   | タイトルショート | UILabel     | 3        |
| 共通                   | タイトルロング | UILabel     | 4        |
| 共通                   | サービス名 | UILabel     | 5        |
| 共通                   | リンク | UIButton、UIImageView、UILabelなど、 UIViewのサブクラス     | 6        |
| 共通                   |インフォメーションアイコン|UIViewのサブクラス（20x20以上のサイズが必要です。適切に表示されるよう調整してください。またUser InterAction Enabled をOnにしてください）|8|


UITableViewDataSourceの実装時における注意事項
---------------------------------------------

*tableView(_ tableView: UITableView, numberOfRowsInSection section: Int)*
広告を含んだデータソース元となる配列のカウントを使用すれば良い

*tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath)*
広告を含んだデータソース元となる配列を利用し、広告行の判定および広告表示用のセルを取得し利用する。

(任意) リスト表示を更新する際の注意
-----------------------------------

ユーザデータのプルリフレッシュ（pull to refresh）、 追加読み込み（load
more）時にUITableView\#reloadDataを実行する前に必ず、
*array(sid: String, tag: String, array: [AnyObject]?)* を呼び、
更新されたコンテツ要素(array)を渡してください

広告デリゲートを設定する
------------------------

AMoAdNativeListViewDelegate プロトコルを実装したオブジェクトを
*tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath)* メソッドのdelegate引数に指定します。
    

### タイミング

!["Delegate Timing"](Images/callback_timing.png)

### ステータス

!["Delegate Status"](Images/callback_status.png)

広告のタップ回数を設定する
--------------------------

AMoAdNativeViewCoderを使用することで広告のタップ回数（ダブルクリックの場合は「2」）を指定できます。

```swift
let coder = AMoAdNativeViewCoder()
coder.numberOfTapsRequired = 2
```

文字列に属性を設定する
----------------------

AMoAdNativeViewCoderを生成し、サービス名、テキストショート、テキストロングの
各プロパティにNSDictionaryオブジェクトでNSAttributedStringに設定する
attributes引数の値を指定してください。
registerTableViewにcoderを渡すことで文字列に属性を設定できます。

```swift
let coder = AMoAdNativeViewCoder()
coder.numberOfTapsRequired = 2
let paragraphStyle = NSMutableParagraphStyle()
paragraphStyle.minimumLineHeight = 24
paragraphStyle.maximumLineHeight = 24
coder.serviceNameAttributes = [
  NSAttributedString.Key.foregroundColor: UIColor.yellow,
  NSAttributedString.Key.font: UIFont.systemFont(ofSize: 14)
]
```

導入に必要な実装手順（UICollectionView）
========================================

UITableViewへの導入とおおよそ共通ですが、広告用セルの登録と広告デリゲートの設定に使用するメソッドが異なります。

広告用セルの登録
------------------------------------------

```swift
func register(sid: String, tag: String, collectionView: UICollectionView, nib: UINib, coder: AMoAdNativeViewCoder? = nil)
```

広告デリゲートを設定する
------------------------

AMoAdNativeListViewDelegate プロトコルを実装したオブジェクトを
*collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell* メソッドのdelegate引数に指定します。



## サンプルソースコード

```
import UIKit
import AMoAd

class ViewController: UIViewController {
  
  let sid: String = "管理画面から取得したsid"
  let tag = "tag"
  @IBOutlet var tableView: UITableView!
  
  var tableDataSource: [AnyObject] = [AnyObject]()
  
  override func viewDidLoad() {
    super.viewDidLoad()
    
    // Do any additional setup after loading the view.
    let coder = AMoAdNativeViewCoder()
    coder.numberOfTapsRequired = 2
    let paragraphStyle = NSMutableParagraphStyle()
    paragraphStyle.minimumLineHeight = 24
    paragraphStyle.maximumLineHeight = 24
    coder.serviceNameAttributes = [
      NSAttributedString.Key.foregroundColor: UIColor.yellow,
      NSAttributedString.Key.font: UIFont.systemFont(ofSize: 14)
    ]

    // 広告リクエスト
    AMoAdNativeViewManager.shared.prepareAd(sid: self.sid, defaultBeginIndex: 2, defaultInterval: 3, iconPreloading: true, imagePreloading: false)

    // TableViewとの紐付け
    AMoAdNativeViewManager.shared.register(sid: self.sid,
                                           tag: self.tag,
                                           tableView: self.tableView,
                                           nib: UINib(nibName: "NativeListViewCell", bundle: Bundle.main)
                                           coder: coder)
    
    let contents = (0..<30).reduce([String]()) { (current, _) -> [String] in
      return ["この行はアプリのコンテンツです"] + current
    }
    
    self.tableDataSource = AMoAdNativeViewManager.shared.array(sid: self.sid, tag: self.tag, array: contents as [AnyObject])
  }
}

extension ViewController: UITableViewDelegate, UITableViewDataSource {
  func numberOfSections(in tableView: UITableView) -> Int {
    return 1
  }
  
  func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
    return self.tableDataSource.count
  }
  
  func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
    var cell: UITableViewCell!
    if let item = self.tableDataSource[indexPath.row] as? AMoAdNativeViewItem {
      cell = item.tableView(self.tableView, cellForRowAt: indexPath, delegate: self)
    } else {
      cell = tableView.dequeueReusableCell(withIdentifier: "contentCell", for: indexPath)
      cell.textLabel!.text = (self.tableDataSource[indexPath.row] as? String) ?? "この行はアプリのコンテンツです"
    }
    return cell
  }
  
  func tableView(_ tableView: UITableView, heightForRowAt indexPath: IndexPath) -> CGFloat {
    if (self.tableDataSource[indexPath.row] is AMoAdNativeViewItem) {
      return 62.0
    } else {
      return 44.0
    }
  }
}

extension ListViewAdViewController: AMoAdNativeListViewDelegate {
  func amoadNativeDidReceive(sid: String, tag: String, view: UIView, indexPath: IndexPath, state: AMoAdResult) {
    print("\(indexPath.row + 1)行目の広告を受信")
  }
  
  func amoadNativeIconDidReceive(sid: String, tag: String, view: UIView, indexPath: IndexPath, state: AMoAdResult) {
    print("\(indexPath.row + 1)行目のアイコン画像を受信")
  }
  
  func amoadNativeImageDidReceive(sid: String, tag: String, view: UIView, indexPath: IndexPath, state: AMoAdResult) {
    print("\(indexPath.row + 1)行目のメイン画像を受信")
  }
  
  func amoadNativeDidClick(sid: String, tag: String, view: UIView, indexPath: IndexPath) {
    print("\(indexPath.row + 1)行目の広告をクリック")
  }
}
```

補足情報
====================

[ロギング・トレース機能について](Logger)
