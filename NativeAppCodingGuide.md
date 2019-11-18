導入に必要な実装手順（UIView）
==============================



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



広告用のレイアウトファイル作成
------------------------------

Interface Builderを使用して、表示広告種類に応じたxibファイルを作成する。

-   １行テキスト

-   アイコン画像＋テキスト

-   メイン画像＋テキスト

### 各パターン毎に必要なレイアウトを作成する

下記表を参考にレイアウトを作成する

| パターン               | オブジェクト               | クラス                                                       | タグ番号 |
| ---------------------- | -------------------------- | ------------------------------------------------------------ | -------- |
| アイコン画像＋テキスト | アイコン画像               | UIImageView                                                  | 1        |
| メイン画像＋テキスト   | メイン画像                 | UIImageView                                                  | 2        |
| 共通                   | タイトルショート           | UILabel                                                      | 3        |
| 共通                   | タイトルロング             | UILabel                                                      | 4        |
| 共通                   | サービス名                 | UILabel                                                      | 5        |
| 共通                   | リンク                     | UIButton、UIImageView、UILabelなど、 UIViewのサブクラス      | 6        |
| 共通                   | インフォメーションアイコン | UIViewのサブクラス（20x20以上のサイズが必要です。適切に表示されるよう調整してください。またUser InterAction Enabled をOnにしてください） | 8        |



広告を表示する(renderAd)
--------------

*renderAd* メソッドを呼び出すことで広告を表示します。

広告がメインビューに埋め込まれている場合、引数で指定したViewに対して描画します。

*renderAd* メソッドの引数は以下のとおりです

| 引数     | reqired | 型                     | デフォルト値 | 説明                                                         |
| -------- | ------- | ---------------------- | ------------ | ------------------------------------------------------------ |
| sid      | ●       | String                 |              | 管理画面から取得したSIDを指定してください                    |
| tag      | ●       | String                 |              | 同じsidを複数のビューで使用するときの識別子<br>任意の文字列を指定してください |
| view     | ●       | UIView                 |              | 広告View                                                     |
| coder    |         | AMoAdNativeViewCoder   | nil          | 広告描画情報                                                 |
| delegate |         | AMoAdNativeAppDelegate | nil          | 広告デリゲート                                               |



広告デリゲートを設定する
------------------------

AMoAdNativeAppDelegate プロトコルを実装したオブジェクトを renderAd
メソッドのdelegate引数に指定します。

AMoAdNativeAppDelegateで使用できるメソッドは以下です

```swift
/// 【ネイティブ（App）】デリゲート
@objc public protocol AMoAdNativeAppDelegate {
  /// 広告受信時に呼び出される
  /// @param sid 管理画面から取得した64文字の英数字
  /// @param tag 同じsidを複数のビューで使用するときの識別子<br />任意の文字列を指定できます
  /// @param view 広告ビュー
  /// @param state 広告受信結果
  @objc optional func amoadNativeDidReceive(sid: String, tag: String, view: UIView, state: AMoAdResult)
  /// アイコン受信時に呼び出される
  /// @param sid 管理画面から取得した64文字の英数字
  /// @param tag 同じsidを複数のビューで使用するときの識別子<br />任意の文字列を指定できます
  /// @param view 広告ビュー
  /// @param state 広告受信結果
  @objc optional func amoadNativeIconDidReceive(sid: String, tag: String, view: UIView, state: AMoAdResult)
  /// メイン画像受信時に呼び出される
  /// @param sid 管理画面から取得した64文字の英数字
  /// @param tag 同じsidを複数のビューで使用するときの識別子<br />任意の文字列を指定できます
  /// @param view 広告ビュー
  /// @param state 広告受信結果
  @objc optional func amoadNativeImageDidReceive(sid: String, tag: String, view: UIView, state: AMoAdResult)
  /// 広告クリック時に呼び出される
  /// @param sid 管理画面から取得した64文字の英数字
  /// @param tag 同じsidを複数のビューで使用するときの識別子<br />任意の文字列を指定できます
  /// @param view 広告ビュー
  @objc optional func amoadNativeDidClick(sid: String, tag: String, view: UIView)
}

```



### タイミング

!["Delegate Timing"](Images/callback_timing.png)

### ステータス

!["Delegate Status"](Images/callback_status.png)

広告のタップ回数を設定する
--------------------------

広告のタップ回数（ダブルクリックの場合は「2」）を指定できます。

```swift
let coder = AMoAdNativeViewCoder()
coder.numberOfTapsRequired = 2
AMoAdNativeViewManager.shared.renderAd(sid: "管理画面から取得したsid", tag: "任意の文字列", view: adView, coder: coder, delegate: self)
```

文字列に属性を設定する
----------------------

AMoAdNativeViewCoderを生成し、サービス名、テキストショート、テキストロングの
各プロパティにNSDictionaryオブジェクトでNSAttributedStringに設定する
attributes引数の値を指定してください。
renderAdにcoderを渡すことで文字列に属性を設定できます。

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
AMoAdNativeViewManager.shared.renderAd(sid: "管理画面から取得したsid", tag: "任意の文字列", view: adView, coder: coder, delegate: self)
```

広告表示を更新する
------------------

```swift
AMoAdNativeViewManager.shared.updateAd(sid: "管理画面から取得したsid", tag: "任意の文字列")
```

広告表示をクリアする
--------------------

tagを指定しなかった場合は同一sidの広告が全てクリアされます
```swift
AMoAdNativeViewManager.shared.clearAd(sid: "管理画面から取得したsid", tag: "任意の文字列")
```



## サンプルソースコード

```swift
import UIKit
import AMoAd

class ViewController: UIViewController {
  
  let sid: String = "管理画面から取得したsid"
  let tag = "tag"
  @IBOutlet var adView: UIView!
  
  override func viewDidLoad() {
    super.viewDidLoad()
    
    // Do any additional setup after loading the view.
    AMoAdNativeViewManager.shared.prepareAd(sid: self.sid, iconPreloading: true, imagePreloading: true)
    
    AMoAdNativeViewManager.shared.renderAd(sid: self.sid, tag: self.tag, view: adView, delegate: self)
  }
  
}

extension ViewController: AMoAdNativeAppDelegate {
  
  func amoadNativeDidReceive(sid: String, tag: String, view: UIView, state: AMoAdResult) {
    // 広告を受信
  }
  
  func amoadNativeIconDidReceive(sid: String, tag: String, view: UIView, state: AMoAdResult) {
    // アイコン画像を受信
  }
  
  func amoadNativeImageDidReceive(sid: String, tag: String, view: UIView, state: AMoAdResult) {
    // メイン画像を受信
  }
  
  func amoadNativeDidClick(sid: String, tag: String, view: UIView) {
    // 広告をクリック
  }
}

```



補足情報
====================


[ロギング・トレース機能について](Logger)