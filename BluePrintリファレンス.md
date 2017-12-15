このページは、SsPlayerコンポーネント/ウィジェットの、BluePrint関数リファレンスです。
SpriteStudioプラグインについてはコチラ、SpriteStudio本体についてはコチラをご覧下さい。

# Play / Play by Index
8_1_play

アニメーションの再生を行います。
Play はアニメーション名，Play by Index はインデックスで指定します。
この引数で設定した各項目は、再生開始後にも変更が可能です。
ループ回数分の再生を終了した場合、アニメーションの最終フレームの状態で停止します。

# Get Playing Animation Name / Get Playing Animation Index
8_2_getplayinganimationname
現在再生中の アニメーション名 / インデックス を取得します。
 

#Pause / Resume
8_3_pause_resume
各種設定を維持したまま、アニメーションを 一時停止/再開 します。

 

#Is Playing
8_4_isplaying
現在、アニメーションを再生中かどうかを取得します。

 

# Get Num Anim Packs / Get Num Animations / Get Num Animations by Index
8_5_getnumanimpacks

セットされているSsProjectアセットに含まれているアニメーション数を取得します。

 

# Get Play Frame / Set Play Frame
8_6_getplayframe

現在のフレームを 取得 / 設定 します。

 

# Get Loop Count / Set Loop Count
8_7_getloopcount

残りループ数を 取得 / 設定 します。

０以下の値では無限ループとなります。

 

# Is Round Trip / Set Round Trip
8_8_isroundtrip

往復再生するかどうかを 取得 / 設定 します。

往復再生中のループ回数は、片道で１回とカウントされます。

 

# Get Play Rate / Set Play Rate
8_9_getplayrate

再生速度を 取得 / 設定 します。

1.0 で通常再生です。マイナスの値で逆再生になります。

 

# Get Flip H / Set Flip H / Get Flip V / Set Flip V
8_10_getfliph

水平/垂直反転状態を 取得 / 設定 します。

Hが水平、Vが垂直です。

 

# Add Texture Replacement / Add Texture Replacement by Index
8_11_addtexturereplacement

特定のパーツに対して、テクスチャの入れ替え登録を行います。

 

# Remove Texture Replacement / Remove Texture Replacement by Index / Remove Texture Replacement All
8_12_removetexturereplacement

パーツに対するテクスチャ入れ替え登録を解除します。

 

# Update Player
8_13_updateplayer

１フレーム分のアニメーションの更新を行います。

プロパティの「Auto Update」をOFFにした場合に使用します。

 

# Get Render Target
8_13_getrendertarget

描画モードが OffScreenPlane か OffScreenOnly の場合に、レンダーターゲットテクスチャを取得します。

 

# Get Part Color Label / Get Part Color Label by Index
GetPartColorLabel

指定したパーツのカラーラベルを取得します。
※ カラーラベルはSpriteStudio5.6.0で追加された機能です。
※ この機能は「v1.1.0_UE4.10_SS5.6.0」以降で使用可能です。

 

# On Ss End Play
8_14_onssendplay

アニメーションの再生終了時に呼び出されるイベントです。

 

# On Ss User Data
8_15_onssuserdata

アニメーションに設定されたユーザーデータのキーフレームが再生された際に呼び出されるイベントです。

User Data 構造体を Break すると、個々の要素にアクセス出来ます。

 

# SpawnSsPlayerAtLocation / SpawnSsPlayerAtLocationByIndex
8_16_spawnssplayeratlocation

指定したアニメーションをセットしたSsPlayerActorを生成し、アニメーションを単発再生します。主にエフェクト等の用途での使用を想定しています。

static関数のため、LevelBluePrint等からの呼び出しが可能です。

AutoDestroyをOFFにした場合は、使用者側でActorの寿命を管理する必要があります。

戻り値はSsPlayerActorへの参照です。再生開始後に直接操作することも可能です。