## はじめに

### AMoAd SDK の導入
[SDK 導入ガイド](SDK-導入ガイド) に従い、プロジェクトに SDK を追加してください。

### 画面向きの設定
動画広告ごとに適した向きで動画を再生するために、アプリの画面向きを縦横どちらも許可することを推奨します。

Target の General > Deployment Info > Device Orientation で下記を選択します。
- Portrait
- Landscape Left
- Landscape Right



## 広告を表示する
初めに、 AMoAdInterstitialVideo クラスのインスタンスを取得します。

```swift
var afioInterstitial: AMoAdInterstitialVideo!
...
self.afioInterstitial = AMoAdInterstitialVideo.shared(sid: self.sid, tag: self.tag)
```

| 変数名 | 型 | 説明 |
| :-: | :-: | --- |
| sid | NSString | 管理画面で広告枠を作成したときに発行される ID |
| tag | NSString | 同一 SID で複数の広告を表示するための任意の識別 ID |


取得したインスタンスを使用して、広告をロードします。

```objective-c
self.afioInterstitial.load()
```

広告のロードが完了したことを確認し、広告を表示します。

```swift
guard self.afioInterstitial.isLoaded else { return }
self.afioInterstitial.show()
```

## 通知を受ける
取得したインスタンスに delegate を設定すると、イベントの通知を受けることができます。

```objective-c
func amoadInterstitialVideoDidLoadAd(amoadInterstitialVideo: AMoAdInterstitialVideo, result: AMoAdResult) {
    // 広告の取得が完了しました
  }
  
  func amoadInterstitialVideoDidStart(amoadInterstitialVideo: AMoAdInterstitialVideo) {
    // 動画の再生を開始しました
  }
  
  func amoadInterstitialVideoDidComplete(amoadInterstitialVideo: AMoAdInterstitialVideo) {
    // 動画の再生が完了しました
  }
  
  func amoadInterstitialVideoDidFailToPlay(amoadInterstitialVideo: AMoAdInterstitialVideo) {
    // 動画の再生に失敗しました
  }
  
  func amoadInterstitialVideoDidShow(amoadInterstitialVideo: AMoAdInterstitialVideo) {
    // 広告を表示しました
  }
  
  func amoadInterstitialVideoWillDismiss(amoadInterstitialVideo: AMoAdInterstitialVideo) {
    // 広告を閉じました
  }
  
  func amoadInterstitialVideoDidClickAd(amoadInterstitialVideo: AMoAdInterstitialVideo) {
    // 広告をクリックしました
  }
```

## オプション設定

### 広告キャンセルの許可設定
動画の再生中に、ユーザが × ボタンをタップして広告を閉じることを許可するかを設定します。
初期設定は、広告を閉じることを許可します。

```objective-c
self.afioInterstitial.isCancellable = true
```
