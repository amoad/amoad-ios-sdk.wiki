広告を表示するスクリプト
========================

コーディングの流れ
------------------

1.  管理画面から発行されるsidを指定してモジュールを登録します。  

  ```swift
  AMoAdInterstitial.registerAd(sid: "管理画面から発行されるsid")
  ```

2.  パネル画像をUIImageオブジェクトで設定します（縦・横、必要なほうを設定します）。  
  ```swift
  AMoAdInterstitial.setPortraitPanel(sid: "管理画面から発行されるsid", image: panelImage)
  AMoAdInterstitial.setLandscapePanel(sid: "管理画面から発行されるsid", image: panelImage)
  ```

3.  広告表示後、自動でリロードするかどうかを設定する：デフォルトは *true*  
    *false* を指定した場合、毎回、ロードする必要があります。  
    ```swift
    AMoAdInterstitial.setAutoReload(sid: "管理画面から発行されるsid", isAutoReload: false)
    ```

4.  広告のロードを行う。  
  ```swift
  AMoAdInterstitial.loadAd(sid: "管理画面から発行されるsid") { (sid, result, error) in 
    switch result {
      case .success:
        // 広告を受信
      case .failure:
        // 広告の受信失敗
      case .empty:
        // 空広告を受信
      @unknown default:
        break
    }
  }
  ```

5.  広告を表示したいタイミングで、以下のメソッドを呼び出します。  
  ```swift
  AMoAdInterstitial.showAd(sid: "管理画面から発行されるsid") { (sid, result, error) in 
    switch result {
      case .click:
        // 広告をクリック
      case .close:
        // 広告を閉じた
      case .duplicated:
        // すでに表示している
      case .closeFromApp:
        // アプリから広告を閉じた
      case .failure:
        // 表示失敗
      @unknown default:
        break
    }
  }
  ```

> **Tip**
>
> パネル以外の画像も設定できます。以下を参照してください。
> 画像のサイズについては、 [こちら](Interstitial)をご参照ください。

コーディング例
--------------

**ViewController.swift**

```swift
import UIKit
import AMoAd

class ViewController: UIViewController {
  
  let sid: String = "管理画面から発行されるsid"
  
  override func viewDidLoad() {
    super.viewDidLoad()
    
    AMoAdInterstitial.registerAd(sid: self.sid)

    // 画像をカスタマイズする場合は以下を追加
    AMoAdInterstitial.setPortraitPanel(sid: self.sid, image: UIImage(named: "portrait.png"))
    AMoAdInterstitial.setLandscapePanel(sid: self.sid, image: UIImage(named: "landscape.png"))
    AMoAdInterstitial.setLinkButton(sid: self.sid, image: UIImage(named: "link.png"), highlighted: UIImage(named: "link_highlighted.png"))
    AMoAdInterstitial.setCloseButton(sid: self.sid, image: UIImage(named: "close.png"), highlighted: UIImage(named: "close_highlighted.png"))
    
  }
  
  @IBAction func onTapLoad() {
    AMoAdInterstitial.loadAd(sid: self.sid) { (id, result, error) in
      switch result {
        case .success:
          // 広告を受信
        case .failure:
          // 広告の受信失敗
        case .empty:
          // 空広告を受信
        @unknown default:
          break
      }
    }
  }
  
  @IBAction func onTapShow() {
    guard AMoAdInterstitial.isLoadedAd(sid: self.sid) else {
      // 広告受信前に表示ボタンが押された
      return
    }
    
    AMoAdInterstitial.showAd(sid: self.sid) { (_, result, error) in
      switch result {
        case .click:
          // 広告をクリック
        case .close:
          // 広告を閉じた
        case .duplicated:
          // すでに表示している
        case .closeFromApp:
          // アプリから広告を閉じた
        case .failure:
          // 表示失敗
        @unknown default:
          break
      }
    }
  }
  
}
```

補足情報
---

[ロギング・トレース機能について](Logger)
