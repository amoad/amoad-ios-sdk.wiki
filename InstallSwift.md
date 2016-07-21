# SDK導入ガイド（Swiftの場合の追記）

Bridging HeaderにModulesフォルダ以下のヘッダファイルを追加してください。

```objc
#import "AMoAd.h"
#import "AMoAdAnalytics.h"
#import "AMoAdInfeed.h"
#import "AMoAdInterstitial.h"
#import "AMoAdItem.h"
#import "AMoAdList.h"
#import "AMoAdLogger.h"
#import "AMoAdNativePreRoll.h"
#import "AMoAdNativeView.h"
#import "AMoAdView.h"
#import "AMoAdWeb.h"
```

Bridging Headerが無い場合は、
File > New > File... よりHeader fileを作成し、
ターゲットのBuild Settings > Objective-C Bridging Headerに指定してください。
