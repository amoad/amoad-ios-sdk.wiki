AMoAdネイティブ広告（ネイティブApp）
====================================

ネイティブ広告の種類
--------------------

表示広告種類は、画像の有無、テキストの長さなどによって、以下の3タイプあります。

### 1行テキスト

| 要素                 | 型&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| -------------------- | ------------------------------------------------------------ |
| テキスト（ショート） | UILabel                                                      |
| サービス名           | UILabel                                                      |

### アイコン画像+テキスト

| 要素                 | 型&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| -------------------- | ------------------------------------------------------------ |
| アイコン画像         | UIImage                                                      |
| テキスト（ショート） | UILabel                                                      |
| テキスト（ロング）   | UILabel                                                      |
| サービス名           | UILabel                                                      |

### メイン画像＋テキスト

| 要素                 | 型&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| -------------------- | ------------------------------------------------------------ |
| メイン画像           | UIImage                                                      |
| アイコン画像         | UIImage                                                      |
| テキスト（ショート） | UILabel                                                      |
| テキスト（ロング）   | UILabel                                                      |
| サービス名           | UILabel                                                      |

広告取得数のコントロール
------------------------

広告枠フォーマット「ネイティブApp」は、
管理画面より広告取得数を設定できます。

**管理画面.**

![管理画面](Images/n-admin-01.png)

> **Tip**
>
> 「広告取得数」はSDK内部で同時に取得する件数です。
> 広告表示速度と広告のばらつきに影響しますので調整してください。
> 1に設定すると（効果の高い）同じ広告ばかり表示される可能性があります。

sidとは？
---------

管理画面で広告枠を作成したときに発行されるIDです。
SDKの機能を呼び出すために複数の箇所から参照しますので、
文字列定数などに保持しておくことをお勧めします。

SDKの使い方
-----------

SDKへのアクセスは広告表示マネージャ（AMoAdNativeViewManager）を
使って行います。

Step 1 広告表示マネージャの準備  
prepareAdメソッドを呼び出して広告表示の準備をする。
この時点で広告サーバに広告情報をリクエストします
（画像をプリロードすることもできます）。

> **Tip**
>
> 管理画面の広告枠フォーマット、
> 表示広告種類に合ったprepareAdを呼び出す必要があります。

Step 2 広告テンプレートに広告を描画する  
renderAdメソッドで広告テンプレートに広告を描画します。
広告テンプレート（Xib）は、あらかじめ用意しておきます。

> **Tip**
>
> UIViewの上にUIImageViewとUILabelを配置します。
> 広告要素にはそれぞれ番号が振られており、
> Tagにその番号を指定することで自動的に広告が描画されます。
