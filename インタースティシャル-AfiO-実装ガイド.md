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

```objective-c
@property (nonatomic) AMoAdInterstitialVideo *amoadInterstitialVideo;
...
self.amoadInterstitialVideo = [AMoAdInterstitialVideo sharedInstanceWithSid:sid tag:tag];
```

| 変数名 | 型 | 説明 |
| :-: | :-: | --- |
| sid | NSString | 管理画面で広告枠を作成したときに発行される ID |
| tag | NSString | 同一 SID で複数の広告を表示するための任意の識別 ID |


取得したインスタンスを使用して、広告をロードします。

```objective-c
[self.amoadInterstitialVideo load];
```

広告のロードが完了したことを確認し、広告を表示します。

```objective-c
if (self.amoadInterstitialVideo.isLoaded) {
  [self.amoadInterstitialVideo show];
}
```

## 通知を受ける
取得したインスタンスに delegate を設定すると、イベントの通知を受けることができます。

```objective-c
- (void)amoadInterstitialVideo:(AMoAdInterstitialVideo *)amoadInterstitialVideo didLoadAd:(AMoAdResult)result {
    // 広告のロードが完了した
}

- (void)amoadInterstitialVideoDidStart:(AMoAdInterstitialVideo *)amoadInterstitialVideo {
    // 動画の再生を開始した
}

- (void)amoadInterstitialVideoDidComplete:(AMoAdInterstitialVideo *)amoadInterstitialVideo {
    // 動画を最後まで再生完了した
}

- (void)amoadInterstitialVideoDidFailToPlay:(AMoAdInterstitialVideo *)amoadInterstitialVideo {
    // 動画の再生に失敗した
}

- (void)amoadInterstitialVideoDidShow:(AMoAdInterstitialVideo *)amoadInterstitialVideo {
    // 広告を表示した
}

- (void)amoadInterstitialVideoWillDismiss:(AMoAdInterstitialVideo *)amoadInterstitialVideo {
    // 広告を閉じた
}

- (void)amoadInterstitialVideoDidClickAd:(AMoAdInterstitialVideo *)amoadInterstitialVideo {
    // 広告がクリックされた
}
```

## オプション設定

### 広告キャンセルの許可設定
動画の再生中に、ユーザが × ボタンをタップして広告を閉じることを許可するかを設定します。
初期設定は、広告を閉じることを許可します。

```objective-c
self.amoadInterstitialVideo.cancellable = YES;
```

## Swift での実装例

AMoAdInterstitialVideo クラスのインスタンスを取得します。

```swift
private var amoadInterstitialVideo: AMoAdInterstitialVideo!
...
self.amoadInterstitialVideo = AMoAdInterstitialVideo.sharedInstance(withSid: sid, tag: tag)
```

取得したインスタンスを使用して、広告をロードします。

```swift
self.amoadInterstitialVideo.load()
```

広告のロードが完了したことを確認し、広告を表示します。

```swift
if self.amoadInterstitialVideo.isLoaded {
  self.amoadInterstitialVideo.show()
}
```

取得したインスタンスに delegate を設定して、イベントの通知を受けます。

```swift
func amoadInterstitialVideo(_ amoadInterstitialVideo: AMoAdInterstitialVideo!, didLoadAd result: AMoAdResult) {
    // 広告のロードが完了した
}
func amoadInterstitialVideoDidStart(_ amoadInterstitialVideo: AMoAdInterstitialVideo!) {
    // 動画の再生を開始した
}
func amoadInterstitialVideoDidComplete(_ amoadInterstitialVideo: AMoAdInterstitialVideo!) {
    // 動画を最後まで再生完了した
}
func amoadInterstitialVideoDidFailToPlay(_ amoadInterstitialVideo: AMoAdInterstitialVideo!) {
    // 動画の再生に失敗した
}
func amoadInterstitialVideoDidShow(_ amoadInterstitialVideo: AMoAdInterstitialVideo!) {
    // 広告を表示した
}
func amoadInterstitialVideoWillDismiss(_ amoadInterstitialVideo: AMoAdInterstitialVideo!) {
    // 広告を閉じた
}
func amoadInterstitialVideoDidClickAd(_ amoadInterstitialVideo: AMoAdInterstitialVideo!) {
    // 広告がクリックされた
}
```

動画の再生中に、ユーザが × ボタンをタップして広告を閉じることを許可するかを設定します。

```swift
self.amoadInterstitialVideo.isCancellable = true
```