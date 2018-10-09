# SDK導入ガイド（Swiftの場合の追記）

Bridging HeaderにModulesフォルダ以下のヘッダファイルを追加してください。

```objc
#import <AMoAd/AMoAd.h>
#import <AMoAd/AMoAdAnalytics.h>
#import <AMoAd/AMoAdInfeed.h>
#import <AMoAd/AMoAdInterstitial.h>
#import <AMoAd/AMoAdItem.h>
#import <AMoAd/AMoAdList.h>
#import <AMoAd/AMoAdLogger.h>
#import <AMoAd/AMoAdNativePreRoll.h>
#import <AMoAd/AMoAdNativeView.h>
#import <AMoAd/AMoAdView.h>
#import <AMoAd/AMoAdWeb.h>
```

Bridging Headerが無い場合は、
File > New > File... よりHeader fileを作成し、
ターゲットのBuild Settings > Objective-C Bridging Headerに指定してください。
