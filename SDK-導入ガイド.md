## 対応バージョン
iOS 9.0 以降、 Xcode 10.1 以降

## AMoAd SDK の追加
CocoaPodsをお使いの場合はPodfileに以下を追加してください。
```
pod "AMoAd"
```

手動でインストールする場合は、Project Navigator を開き、 Modules フォルダ以下のファイルをすべてドラッグ＆ドロップします。

![AMoAd SDKの追加](Images/SDK01.png)

## 関連フレームワークの追加
Target の General > Linked Frameworks and Libraries に下記フレームワークを追加します。

| Name | Status |
| --- | :-: |
| libAMoAd.a | Required |
| AdSupport.framework | Required |
| AVFoundation.framework | Required |
| CoreMedia.framework | Required |
| ImageIO.framework | Required |
| StoreKit.framework | Required |

![関連フレームワークの追加](Images/FW01.png)

## リンクオプションの追加

Target の Build Settings > Linking > Other Linker Flags に `-ObjC` を追加します。

![リンクオプションの追加](Images/LN01.png)

## ATS ( App Transport Security ) を抑制する
アプリで ( HTTPS ではない ) HTTP 通信を行う場合、 Target の Info > Custom iOS Target Properties に下記を追加します。

- App Transport Security Settings
    - Allow Arbitrary Loads: YES


## ( Swift ) Bridging Header の設定
Modules フォルダ以下のすべてのヘッダファイルを Bridging Header に追加してください。
