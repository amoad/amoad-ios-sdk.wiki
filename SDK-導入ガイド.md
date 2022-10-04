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

## 補足情報

本SDKはSwiftで作成されています。Objective-Cへのインポートに関してはサポート担当までご連絡ください。