# SkyMissionの設計

[作品紹介](../README.md) · [操作とビルド](README.md) · [設定ファイル一覧](Settings.md)

## ミッションの進行と再挑戦

ゲームは1/60秒ごとに機体を動かし、命中を発生順に反映してから[任務の進行と勝敗](../Game/Mission/MissionState.cpp#L60-L77)を判定します。[描画時](../Game/Application/Application.cpp)には前後の位置を補間し、機体と画面上の目標枠が一緒に動くようにしています。

空母を紹介する場面では、操縦を続けたまま3秒間だけカメラを空母に向けます。一方、増援の紹介中は戦闘を止めます。司令官の報告が途中で切れないよう、[無線の終了を待ってから次の演出に移ります](../Game/Scene/FlightSceneCinematic.cpp)。

再挑戦では、開始時に保存した機体や任務の状態を[まとめて復元](../Game/Scene/FlightSceneRestart.cpp)します。モデルは読み込み直さず、画面サイズは現在の値を使います。

## 敵機の動き

高速ですれ違う場面では、現在の距離だけで判断すると離脱が遅れます。そこで、両機が今の速度と向きで飛び続けた場合に、どこまで近づくかを予測します。

離脱後は経過時間、離脱方向に進んだ距離、自機との距離を使って反転を判断します。全機が一斉に向き直らないよう、編隊内の位置に応じて必要な距離を変えています。

[行動の切り替え](../Game/Aircraft/AircraftAIController.cpp#L57-L114) · [敵機AIの設定](../Assets/Aircraft/F4U4Corsair/aiParameters.json)

## 画面表示と振動

[プレイ画面](Images/gameplay.png)の中央は自機と目標が見えるように空けています。[HUD](../Game/UI/CombatHudPresenter.cpp)と[レーダー](../Game/UI/RadarMapPresenter.cpp)は同じ目標情報を使います。見回し中も敵の移動方向をつかめるよう、レーダーの上は北に固定しました。

コントローラーは撃ち始めに強く短く振動し、連射中は弱い振動を0.1秒間隔で繰り返します。[振動を切り替える処理](../Game/Combat/CombatRumble.cpp#L64-L73)と[強さや間隔の設定](../Assets/Combat/rumble.json)を分け、再ビルドせずに手応えを調整できるようにしました。

## モデルの読み込みと描画

初回に変換した頂点やパーツの位置を[ファイルに保存](../Engine/Resources/Mesh/ModelGeometryCache.cpp)し、元データと読み込み条件が同じなら次回も使います。

飛行中は、艦船が画面上で小さくなるほど[簡略化したモデル](../Engine/Resources/Mesh/ModelLod.cpp)に切り替えます。[画面の外にあるモデル](../Engine/Renderer/Frame/RenderVisibility.cpp)は描画を省きます。海面はカメラの近くを細かく、遠くを粗く分割しています。
