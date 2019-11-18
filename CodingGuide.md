概要
====

AMoAd SDK for
iOS（以下、本SDKと表記します）は、iOSデベロッパーが自らのアプリケーションにAMoAdが配信する広告を表示させるためのツールキットです。AMoAd
Webサイトで発行する固有IDを指定してアプリケーションに個別の広告を配信します。

実装方法
========

本SDKはInterface
Builder（Xib/Storyboard）にAMoAdViewを配置することで画面に広告を表示することができます。

UIImageView
-----------

1.  Interface BuilderにUIImageViewを配置します。

!["UIImageView"](Images/B5_1.png)

> **Tip**
>
> AMoAdViewはUIImageViewのサブクラスなので最初の広告が表示されるまでに表示する画像を指定することができます。

Custom Class
------------

![Custom Class](Images/B5_2.png)

1.  Identity InspectorのCustom Classに「AMoAdView」を指定します。

2.  User Defined Runtime
    Attributesに管理画面から発行されるsidをセットする。

3. rotate\_transition、click\_transitionを設定する。

| Key Path          | Type   | Value                                                        |
| ----------------- | ------ | ------------------------------------------------------------ |
| sid               | String | 管理画面から発行されるSIDを設定してください（※必須）         |
| rotate_transition | String | 広告ローテーション時のトランジションを設定する<br>"none": なし（デフォルト）<br>"curl_up": 巻き上げ<br>"curl_down": 巻き下げ<br>"flip_from_left": 左フリップ<br>"flip_from_right": 右フリップ |
| click_transition  | String | 広告クリック時のトランジションを設定する<br>"none": なし（デフォルト）<br>"jump": ジャンプ |


> **Tip**
>
> AMoAdViewをソースコードで生成する場合は、「APPENDIX B
> 広告をソースコードで生成する」を参照ください。

デリゲート
==========

AMoAdViewDelegateプロトコルを採用することでSDKからの通知を受け取ることが可能です。通知の種類は以下の通りです。
|メソッド|通知内容|
| -- | -- |
|amoadViewDidReceiveAd|受信成功|
|amoadViewDidReceiveEmptyAd|空広告の受信|
|amoadViewDidFailToReceiveAd|受信失敗|
|amoadViewDidClick|広告のクリック|
|amoadViewWillClickBack|広告をクリックしアプリに戻ってくる直前|
|amoadViewDidClickBack|広告をクリックしアプリに戻ってきた|


サンプルコード
-----------------------

**ViewController.swift**

```swift
import UIKit
import AMoAd

class ViewController: UIViewController {
  
  @IBOutlet weak var amoadView: AMoAdView!
  
  override func viewDidLoad() {
    super.viewDidLoad()
    
    // Do any additional setup after loading the view.
    amoadView.delegate = self
  }
}

extension ViewController: AMoAdViewDelegate {
  func amoadViewDidReceiveAd(view amoadView: AMoAdView) {
    // 広告を受信
  }
  
  func amoadViewDidReceiveEmptyAd(view amoadView: AMoAdView) {
    // 空広告を受信
  }
  
  func amoadViewDidFailToReceiveAd(error: Error) {
    // 広告の受信失敗
  }
  
  func amoadViewDidClick(view amoadView: AMoAdView) {
    // 広告をクリック
  }
  
  func amoadViewWillClickBack(view amoadView: AMoAdView) {
    // 広告をクリックしアプリに戻ってくる直前
  }
  
  func amoadViewDidClickBack(view amoadView: AMoAdView) {
    // 広告をクリックしアプリに戻ってきた
  }
}
```



ローテーションの開始・停止
==========================

本SDKは、管理画面の「自動更新間隔」で指定された間隔で自動的に広告をローテーション表示します。ローテーションさせたくない場合やAdMob広告ネットワークメディエーション等の外部機能でAMoAd
SDKを制御する際は、管理画面の「自動更新間隔」に「0」を設定してください。

> **Tip**
>
> ソースコードからローテーションを止めたり間隔を制御することはできません。

テスト検証について
==================

組み込みが正しく行われたかどうかは、管理画面から発行されるsidを設定していただくことで、確認いただけます。
広告枠を作成いただくと、AMoAdで広告枠の審査を行わせていただきます。広告枠の審査が完了するまでは、以下のバナーが表示されます。

![テスト検証](Images/B8_1.png)

> **Tip**
>
> 広告枠の審査が完了すると、広告主から提供されている広告が配信されるようになります。

APPENDIX A. API仕様
===================

AMoAdView
---------

AMoAd SDK for iOS で公開されているAPIを以下にまとめます。

### フレームを指定して初期化する

```swift
public override init(frame: CGRect)
```

### 初期表示画像・ハイライト画像を指定して初期化する
```swift
public init(image: UIImage?, highlightedImage: UIImage?, adjustMode: AMoAdAdjustMode)
```

### CGRectZeroで初期化する
```swift
public convenience init()
```

### 初期表示画像を指定して初期化する（広告サイズ調整：固定）
```swift
public override convenience init(image: UIImage?)
```


### 初期表示画像・ハイライト画像を指定して初期化する（広告サイズ調整：固定）
```swift
public override convenience init(image: UIImage?, highlightedImage: UIImage?)
```

| パラメータ名    | Type                 | Value                                                |
| --------------- | -------------------- | ---------------------------------------------------- |
| sid             | String               | 管理画面から発行されるsidを設定してください          |
| horizontalAlign | AMoAdHorizontalAlign | 水平方向の表示位置。デフォルトは *.none* (x座標指定) |
| verticalAlign   | AMoAdVerticalAlign   | 垂直方向の表示位置。デフォルトは *.none* (y座標指定) |
| adjustMode      | AMoAdAdjustMode      | 広告サイズの調整。デフォルトは *.fixed*              |

**Tip**

> 広告サイズの調整にレスポンシブを選択すると、端末のサイズに合わせて広告が拡大縮小します。

### show

非表示になっている広告を表示します（生成された広告はデフォルトで表示されています）

### hide

広告を非表示にします。


APPENDIX B. 広告をソースコードで生成する
========================================

本SDKでは広告の生成をソースコードで行うこともできます。その場合でもシングルトン・パターンなどで生成を管理する必要はなく、各画面に同じ固有IDを設定することで広告を内部的に共有します。APIの詳細については「APPENDIX
A API仕様」を参照ください。


サンプルコード
-----------------------

**ViewController.swift**

```swift
import UIKit
import AMoAd

class ViewController: UIViewController {
  
  var sid: String = "管理画面から取得したsid"
  
  override func viewDidLoad() {
    super.viewDidLoad()
    
    // Do any additional setup after loading the view.
    let adView = AMoAdView(frame: .zero)
    
    adView.sid = self.sid
    adView.delegate = self
    adView.rotateTransition = .curlUp
    adView.horizontalAlign = .center
    adView.verticalAlign = .bottom

    self.view.addSubView(adView)

  }
}

extension ViewController: AMoAdViewDelegate {
  func amoadViewDidReceiveAd(view amoadView: AMoAdView) {
    // 広告を受信
  }
  
  func amoadViewDidReceiveEmptyAd(view amoadView: AMoAdView) {
    // 空広告を受信
  }
  
  func amoadViewDidFailToReceiveAd(error: Error) {
    // 広告の受信失敗
  }
  
  func amoadViewDidClick(view amoadView: AMoAdView) {
    // 広告をクリック
  }
  
  func amoadViewWillClickBack(view amoadView: AMoAdView) {
    // 広告をクリックしアプリに戻ってくる直前
  }
  
  func amoadViewDidClickBack(view amoadView: AMoAdView) {
    // 広告をクリックしアプリに戻ってきた
  }
}

```

> **Tip**
>
> 各画面で同じ固有IDの広告を生成して追加することで広告情報が共有されます。

補足情報
====================

[ロギング・トレース機能について](Logger)
