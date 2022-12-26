## 対応バージョン
iOS 11.0 以降、 Xcode 14.0 以降

## AMoAd SDK の追加
CocoaPodsをお使いの場合、Podfileに以下を追加してください。
```
pod "AMoAd"
```



## Info.plistの編集

### IDFA取得の許諾ダイアログの文言を追加

[Apple公式ドキュメント](https://developer.apple.com/documentation/bundleresources/information_property_list/nsusertrackingusagedescription)を参考にIDFA取得の許諾ダイアログの文言をセットしてください。

#### 追加方法

1. `Info.plist`に要素（キー名:`Privacy - Tracking Usage Description`、タイプ: `String`）を追加
2. Valueに任意の文字列をセットしてください

### AdNetwork IDの追加

[Apple公式ドキュメント](https://developer.apple.com/documentation/storekit/skadnetwork/configuring_the_participating_apps)を参考にAMoAdのAdNetworkIDを追加してください。

AdNetworkIDを追加しなかった場合、コンバージョン計測ができなくなりますのでご注意ください。

#### 追加方法

1. `Info.plist`に要素（キー名:`SKAdNetworkItems`、タイプ: `Array`）を追加
2. 1の要素にAMoAdのAdNetworkID（`866k9ut3g3.skadnetwork`）を追加してください

### 設定例
<img src='Images/infoplist.png'>

### SKAdNetwork計測導入方法
- SKAdNetwork計測を行う場合,AMoAdSDKバージョンをv6.1.12以上に設定してください。

#### Info.plistにAMoAdのネットワークIDを追加
SKAdNetworkIdentifierにAMoAdのネットワークIDである「866k9ut3g3.skadnetwork」を追加してください。

- コードで追加する場合
```
<key>SKAdNetworkItems</key>
<array>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>866k9ut3g3.skadnetwork</string>
  </dict>
</array>
```

- xcodeで追加する場合
<img width="800" alt="スクリーンショット 2022-12-19 16.49.10.png (15.2 kB)" src="https://amoad-esa.s3-ap-northeast-1.amazonaws.com/uploads/production/attachments/5063/2022/12/19/129219/fe861182-fd4f-41cf-b6d7-327f7608b8bf.png">


#### Source App Idの設定

- アプリ起動時または広告リクエスト前の任意のタイミングでSource App Idを設定する
    - AMoAdSKAdSettingクラスのsetSourceAppIdから設定する。

※SourceAppIdを設定した場合でも、SKAdNetwork計測を行っていない枠の配信は可能です。<br/>
なのでアプリ内で一つでもSKAdNetwork計測を行う広告枠が存在する場合SourceAppIdの設定をお願いします。


```swift
import UIKit
import AMoAd

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate, UISplitViewControllerDelegate {
  
  ~~~ 
  
  func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    AMoAdSKAdSetting.shared.setSourceAppId(sourceAppId: "Appstoreに公開されているAPP ID")
    return true
  }
  
  ~~~
}
```


## 補足情報

本SDKはSwiftで作成されています。Objective-Cへのインポートに関してはサポート担当までご連絡ください。