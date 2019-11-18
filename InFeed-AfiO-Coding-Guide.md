導入に必要な実装手順
====================

広告準備および事前取得（prepareAd）
------------------------------------------

この処理を実行する事により、SID毎に必要な広告の事前取得を行います。

| 引数名          | 説明                                                         |
| --------------- | ------------------------------------------------------------ |
| sid             | 管理画面から発行される SID を設定してください                |
| iconPreloading  | アイコン画像の読み込み処理タイミングについて。true：広告取得時に読み込み処理を実施する。false（デフォルト値）：広告表示時に読み込み処理を実施 |
| imagePreloading | メイン画像の読み込み処理タイミングについて。true：広告取得時に読み込み処理を実施する。false（デフォルト値）：広告表示時に読み込み処理を実施 |

広告用のレイアウトファイル作成
------------------------------

Interface Builderを使用して、下記表を参考にレイアウトを作成する

| 要素     | クラス      | タグ番号 |
| ---------------- | ----------- | -------- |
| アイコン画像     | UIImageView | 1        |
| メイン動画       | AMoAdNativeMainVideoView | 7        |
| タイトルショート | UILabel     | 3        |
| タイトルロング | UILabel     | 4        |
| サービス名 | UILabel     | 5        |
| リンク | UIButton、UIImageView、UILabelなど、 UIViewのサブクラス     | 6        |
| インフォメーションアイコン|UIViewのサブクラス（20x20以上のサイズが必要です。適切に表示されるよう調整してください。またUser InterAction Enabled をOnにしてください）|8|

### レイアウト作成サンプル

**動画用のViewを配置し、クラスとタグ番号を設定する.**

!["Viewのクラスを設定する"](Images/afio_xib_01.png)
!["Viewのタグ番号を設定する"](Images/afio_xib_02.png)

その他のViewも必要に応じて設置し、クラスとタグ番号を設定する

広告を表示する
--------------

```swift
AMoAdNativeViewManager.shared.renderAd(sid: "管理画面から取得したsid", tag: "任意の文字列", view: adView, delegate: self)
```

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

!["Delegate Timing"](Images/afio_callback_timing.png)

### ステータス

!["Delegate Status"](Images/afio_callback_status.png)

広告動画デリゲートを設定する
----------------------------

広告取得後、広告ViewからAMoAdNativeMainVideoViewのインスタンスを取得してください。  
取得したインスタンスに delegate
を設定すると、イベントの通知を受けることができます。

AMoAdNativeVideoAppDelegateでは以下のメソッドが使用可能です

```swift
@objc public protocol AMoAdNativeVideoAppDelegate {
  // 動画の再生を開始した
  @objc func amoadNativeVideoDidStart(view: UIView)
  // 動画の再生が完了した
  @objc func amoadNativeVideoDidComplete(view: UIView)
  // 動画の再生に失敗した
  @objc func amoadNativeVideoDidFailToPlay(view: UIView)
}
```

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

補足情報
====================


([ロギング・トレース機能について](Logger))