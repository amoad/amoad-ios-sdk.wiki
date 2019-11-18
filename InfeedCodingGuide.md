広告を表示する
==============

実装の流れ
----------

### 広告リクエスト

*AMoAdInfeed.load* メソッドを呼び出しAdListクラスオブジェクト（広告のリスト）を取得します。

### 広告の表示

AdListオブジェクトからAdItemクラスのインスタンスを取り出しViewのtextやimageに設定してください



## API

### AMoAdInfeed

```swift
public static func load(sid: String, completion: @escaping (AMoAdResult, AMoAdList?) -> ()) 
```

### AdList

```swift
/// 広告オブジェクトの配列
public var ads: [AMoAdItem]?
  
/// 表示開始位置
public var beginIndex: Int
  
/// 表示間隔
public var interval: Int
```

### AdItem

```swift
/// アイコン画像URL
@objc public var iconUrl: String?

/// メイン画像URL
@objc public var imageUrl: String?

/// ショートテキスト
@objc public var titleShort: String?

/// ロングテキスト
@objc public var titleLong: String?

/// サービス名
@objc public var serviceName: String?

/// 遷移先URL
@objc public var link: String

/// ユニット番号（広告取得数x4、キャッシュ数x2の場合、0, 1, 2, 3, 0, 1, 2, 3）
@objc public var unitNo: Int

/// クリック時に呼び出す
@objc public func onClick() {
  self.onClick(schemes: nil, handler: nil)
}
```

# 補足情報

([ロギング・トレース機能について](Logger))

