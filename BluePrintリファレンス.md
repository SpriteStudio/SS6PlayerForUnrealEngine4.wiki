このページは、SsPlayerコンポーネント/ウィジェットの、BluePrint関数リファレンスです。  

# Play / Play by Index
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_1_play.png)  
アニメーションの再生を行います。  
Play はアニメーション名，Play by Index はインデックスで指定します。  
この引数で設定した各項目は、再生開始後にも変更が可能です。  
ループ回数分の再生を終了した場合、アニメーションの最終フレームの状態で停止します。  
通常は名前指定での使用を推奨します。インデックスはsspjの更新によって順番が変わってしまう可能性があります。  

# Play Sequence / Play Sequence By Index
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_1_2_playsequence.png)  
シーケンスの再生を行います。  
シーケンスはループや終端での処理方法を含むため、ループや往復再生の指定は出来ません。  
また、負値の再生速度を指定しての逆再生も出来ません。  
タイプが「最終フレームを維持」の場合でも、見た目が変化しないまま再生が続いているものと見做し、OnSsEndPlayは呼び出されません。

# Get Playing Animation Name / Get Playing Animation Index
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_2_getplayinganimationname.png)  
現在再生中の アニメーション名 / インデックス を取得します。  

# Get Playing Sequence Name / Get Playing Sequence Index
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_2_2_getplayingsequencename.png)  
現在再生中の シーケンス名 / インデックス を取得します。

# Pause / Resume
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_3_pause_resume.png)  
各種設定を維持したまま、アニメーションを 一時停止/再開 します。  

# Is Playing
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_4_isplaying.png)  
現在、アニメーションを再生中かどうかを取得します。  

# Is Playing Sequence
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_4_2_isplayingsequence.png)  
現在、シーケンスを再生中かどうかを取得します。  

# Get Num Anim Packs / Get Num Animations / Get Num Animations by Index
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_5_getnumanimpacks.png)  
セットされているSsProjectアセットに含まれているアニメーション数を取得します。  

# Get Num Sequence Packs / Get Num Sequences / Get Num Sequences By Index
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_5_2_getnumsequencepacks.png)  
セットされているSsProjectアセットに含まれているシーケンス数を取得します。

# Get Sequence Index By Id
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_5_3_getsequenceindexbyid.png)  
シーケンスIDからシーケンスインデックスを取得します。  
シーケンスIDとは、SpriteStudioの「シーケンスエディタ」上で「番号」として表示されている任意の数値です。  
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_5_4_sequence_id.png)  
UE4上では名前にFName型を使用して実装しているため、シーケンスIDを使用するメリットは少ないです。  
それでもシーケンスIDからシーケンスを参照したい場合には、この関数を用いてインデックスを取得して利用して下さい。  

# Get Play Frame / Set Play Frame
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_6_getplayframe.png)  
現在のフレームを 取得 / 設定 します。  

# Get Loop Count / Set Loop Count
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_7_getloopcount.png)  
残りループ数を 取得 / 設定 します。    
０以下の値では無限ループとなります。  

# Is Round Trip / Set Round Trip
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_8_isroundtrip.png)  
往復再生するかどうかを 取得 / 設定 します。  
往復再生中のループ回数は、片道で１回とカウントされます。  

# Get Play Rate / Set Play Rate
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_9_getplayrate.png)  
再生速度を 取得 / 設定 します。  
1.0 で通常再生です。マイナスの値で逆再生になります。  

# Get Flip H / Set Flip H / Get Flip V / Set Flip V
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_10_getfliph.png)  
水平/垂直反転状態を 取得 / 設定 します。  
Hが水平、Vが垂直です。  

# Add Texture Replacement / Add Texture Replacement by Index
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_11_addtexturereplacement.png)  
特定のパーツに対して、テクスチャの入れ替え登録を行います。  

# Remove Texture Replacement / Remove Texture Replacement by Index / Remove Texture Replacement All
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_12_removetexturereplacement.png)  
パーツに対するテクスチャ入れ替え登録を解除します。  

# Update Player
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_13_updateplayer.png)  
１フレーム分のアニメーションの更新を行います。  
プロパティの「Auto Update」をOFFにした場合に使用します。  
  
# Get Render Target
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_13_getrendertarget.png)  
描画モードが OffScreenPlane か OffScreenOnly の場合に、レンダーターゲットテクスチャを取得します。  
  
# Get Part Color Label / Get Part Color Label by Index
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/GetPartColorLabel.png)  
指定したパーツのカラーラベルを取得します。  

# On Ss End Play
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_14_onssendplay.png)  
アニメーションの再生終了時に呼び出されるイベントです。  
  
# On Ss User Data
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_15_onssuserdata.png)  
アニメーションに設定されたユーザーデータのキーフレームが再生された際に呼び出されるイベントです。  
User Data 構造体を Break すると、個々の要素にアクセス出来ます。  
 
# SpawnSsPlayerAtLocation / SpawnSsPlayerAtLocationByIndex
![画像](https://github.com/SpriteStudio/SS6PlayerForUnrealEngine4/wiki/image/8_16_spawnssplayeratlocation.png)  
指定したアニメーションをセットしたSsPlayerActorを生成し、アニメーションを単発再生します。主にエフェクト等の用途での使用を想定しています。  
static関数のため、LevelBluePrint等からの呼び出しが可能です。  
AutoDestroyをOFFにした場合は、使用者側でActorの寿命を管理する必要があります。  
戻り値はSsPlayerActorへの参照です。再生開始後に直接操作することも可能です。  