==========================================================

# SS6Player for Unreal Engine

Copyright © CRI Middleware Co., Ltd.

==========================================================
## 概要

OPTPiX SpriteStudio 6 以降で制作したアニメーションデータを Unreal Engine 上で再生するためのプログラムです。  
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/UESS1.png)  
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/UESS2.png)  
プラグイン形式で提供しています。  
OPTPiX SpriteStudio 6 のデータ専用です。OPTPiX SpriteStudio 5を使用する場合は[SS5Player for Unreal Engine 4](https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4/wiki)を使用してください。  
  

## <a name="supported_ue4_version">対応している Unreal Engine のバージョン

- ビルド済みプラグインは、Windows版に対応しています。（Mac版はソースコードのみの提供となりました）
- プラグイン、ソースコードの対応バージョンについては[README](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/blob/master/README.md)を確認してください。
- 以前のバージョンに対応したプレイヤーについては[GitHubの過去Tag](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/releases)から取得してください。
- 基本的に最新バージョンに対応して行きたいと思いますが、Preview版はリリース版での仕様変更が発生する可能性がありますので対応外とさせていただきます。ご了承ください。  

## （重要）SpriteStudio6.0のマスク、メッシュ・ボーン機能の対応について  
SS6PlayerForUE4 Ver1.1.0でSpriteStudio6.0で搭載されたメッシュ・ボーン機能に対応しました。  
SS6PlayerForUE4 Ver1.2.0でSpriteStudio6.0で搭載されたマスク機能に対応しました。  
マスクについて[制限事項がありますのでこちらを参照してください](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/TIPS-%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85)  
  
## <a name="tutorial">チュートリアル

導入手順から、基本的な使い方、まで一通りの情報が下記のリンク先に詳しく書かれています。  
- [SS6PlayerForUE4の導入方法(ヘルプセンター)](http://www.webtech.co.jp/help/ja/spritestudio/guide/output6/unrealengine4/)  
- [Blueprintのリファレンス](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/BluePrint%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9)  
- [SsPlayerコンポーネントのリファレンス](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/Component%E3%80%81Widget%E3%83%97%E3%83%AD%E3%83%91%E3%83%86%E3%82%A3%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9)  
- [ヒストリア様のSpriteStudio記事一覧(SS5Pの情報ですが参考になります)](http://historia.co.jp/?s=SpriteStudio)  </a>
- 既存プロジェクトのSS6PlayerForUE4の更新方法は[こちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4/issues/17)    
- [再インポートの方法はこちら](https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4/issues/7)を参照してください。  
  
  

### <a name="download">取得する

[本プレイヤー](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4)のリポジトリをFork、Clone、またはzip形式でダウンロードし、ローカルにコピーしてください。  
再生に必要なファイルはすべて `Players/Unreal Engine 4` 内にまとまっています。  
続けて[下記の手順](#how_to_install)に従いプラグインをインストールします。

不具合修正や、新規に実装された機能はまずdevelopブランチにコミットされます。  
最新版が必要な場合はdevelopブランチをチェックアウトしてください。

### <a name="how_to_install">インストールする

はじめに下記の手順でUnrealEngineにプラグインをインストールしておきます。

1. プロジェクトフォルダ（.uprojectファイルが存在するフォルダ）のPluginsフォルダ以下に、
SpriteStudio6フォルダをコピーします。

2. プロジェクトを開き、UnrealEngine4の下記のメニューからPluginsウィンドウを開きます。
  Window -> Plugins

3. Pluginsウィンドウの左側のリストから、Installed -> SpriteStudio6 を選択します。

4. OPTPiX SpriteStudio6 Player for UE4 の「Enabled」チェックボックスをONにします。

### <a name="for_mac">Macで使用する場合

C++プロジェクトの場合は、特に追加の手順は必要ありません。
Pluginsフォルダにコピー後に、通常の手順でビルドして下さい。

BPプロジェクトの場合、予めC++プロジェクトに変換しておく必要があります。

C++プロジェクトに変換するには、プロジェクトに空のコードを追加して下さい。
https://docs.unrealengine.com/latest/JPN/Programming/Development/ManagingGameCode/index.html


## <a name="how_to_use">使い方

### <a name="how_to_importsettings">インポート設定を確認する  

編集＞エディタの環境設定でインポート時の挙動を設定する事ができます。  

### <a name="how_to_import">アニメーションをインポートする

アニメーションはsspjファイル単位でインポートします。

 - sspjファイルをContentBrowserにドラッグ＆ドロップして下さい。
 - sspjアセットと、必要なテクスチャがロードされます。
 - sspjアセットをダブルクリックすると、ビューアが起動し、内容を確認出来ます。

### <a name="how_to_play">アニメーションを再生する

#### Actorから利用する
 - Actorを継承したBluePrintを作成し、Componentに「SsPlayer」を追加します。
 - 追加したSsPlayerの「SsAsset」プロパティに、インポートしたsspjアセットをセットします。
 - 具体的なBluePrintからの使用方法については、サンプルプロジェクトを参照して下さい。

#### UMGで利用する
 - WidgetBlueprintのパレットから「Ss Player Widget」を追加します。
 - SsPlayerコンポーネントと同様に利用可能です。
 - 「Ss Player Widget」は、子階層にウィジェットを配置することが出来ます。Ss Player SlotのPartNameにSpriteStudioのパーツ名を入力すると、子ウィジェットはパーツにアタッチされます。
 - 具体的な使用方法については、サンプルプロジェクトを参照して下さい。

#### HUDに利用する
 - SsHUDを継承したBluePrintを作成し、GameModeのHUDに登録します。
 - Actorと同様、SsPlayerコンポーネントを追加し、「bDrawMesh」プロパティをオフにします。
 - （HUDサポートはUE4の古いバージョンに対応して実装されたものです。現在はUMGでの利用を推奨します）

### <a name="sample_program">サンプルプログラム

- `samples\Unreal Engine 4`にアタッチ、コールバック、テクスチャ差し替え、UMG利用等のサンプルプロジェクトが入っていますので参考にしてください。

## <a name="notice">ご注意
### 使用可能なアトリビュートについて  
SpriteStudio上で使用できるアトリビュートだけ表示するには、リポジトリの直下に含まれる「plugins」フォルダを「マイドキュメント\SpriteStudio」にコピーしてください。  
プロジェクト設定の互換性設定に以下の項目が増え、アトリビュートを制限する事が出来ます。  

- SS6PlayerForUnrealEngine4  
  使用できるアトリビュートの詳細は互換性一覧を確認してください。  
  [OPTPiX SpriteStudio 互換性の比較表 SS6PlayerForUnrealEngine4](https://docs.google.com/spreadsheets/d/1mdBaMO6QUVNh6cpvN7WeA5BDknqBgtwkl2QUUFTEuEE/)  
- 設定をカスタマイズする方法  
  [プレイヤー設定のカスタム手順](CustomizePlayerSettingsFile) を参照してください。
- 制限について  
  [こちらのページを参照してください。■TIPS/制限事項](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/TIPS-%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85)

## <a name="inquiry">お問い合わせ

ご質問、ご要望、不具合のご報告は [Issues](../issues) に投稿してください。  
非公開でのお問い合わせを希望される場合は、[ヘルプセンター](https://www.webtech.co.jp/help/ja/spritestudio7/inquiries/ssplayer_tool/) よりお寄せください。  
再現データなどの送付が必要な場合も、上記ヘルプセンター経由でファイルを送信してください。  

==========================================================

株式会社ＣＲＩ・ミドルウェア    
​https://www.cri-mw.co.jp/    
Copyright © CRI Middleware Co., Ltd.

==========================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。