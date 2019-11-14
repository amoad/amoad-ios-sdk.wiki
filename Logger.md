# ロギング・トレース機能
## ログ出力方法

開発時にSDKのログを出力をしたい場合は、ログレベルを調整してください（デフォルトはwarn）

```swift
import AMoAd 

override func viewDidLoad() {
  AMoAdLogger.logLevel = .info
}
```

## トレース出力方法

開発時にSDKのトレースを出力をしたい場合は、
`onTrace` ブロックを登録することでトレース出力をフックしてカスタマイズできます。

```swift
import AMoAdLogger

- (void)viewDidLoad {
  AMoAdLogger.onTrace = { message in
    NSLog("【ユーザ定義】\(message)")
  }
}
```
