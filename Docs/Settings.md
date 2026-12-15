# ゲームの設定を調整する

[操作とビルド](README.md) · [ゲームの設計](Design.md)

設定は起動時にJSONから読み込みます。数値を変えた後は、ゲームを再起動すると反映されます。再挑戦では起動時に読み込んだ値を使います。

## 変更したい項目から探す

| 調整する内容 | 設定ファイル |
| --- | --- |
| 自機の速度や旋回のしやすさ | [飛行パラメーター](../Assets/Aircraft/N1K2JShidenKai/flightParameters.json) |
| 敵機が離脱する距離や旋回の長さ | [敵機AI](../Assets/Aircraft/F4U4Corsair/aiParameters.json) |
| 開始位置や編隊の間隔 | [ミッション](../Assets/Combat/mission.json) |
| カメラの追従、機体の傾きに合わせた画面の回転、揺れ | [カメラ](../Assets/Camera/aircraftCamera.json) |
| ゲームパッドの振動 | [振動設定](../Assets/Combat/rumble.json) |
| 飛行音、効果音、BGM | [音声](../Assets/Sound/audio.json) |
| 煙、飛行機雲、墜落時の演出 | [エフェクト](../Assets/Effects/combatEffects.json) |
| レーダーの範囲、文字の位置、表示文 | [HUDの配置](../Assets/UI/combatHud.json)・[表示文](../Assets/UI/labels.json) |
| カットの長さ、字幕、無線 | [演出一覧](../Assets/Cinematics/cinematics.json) |

自機のフォルダー名は `N1K2JShidenKai` ですが、[機体定義](../Assets/Aircraft/N1K2JShidenKai/N1K2JShidenKai.json)が参照するモデルは零戦の `A6M5Zero.fbx` です。

## 調整例

レーダーの表示範囲を変えるには、HUDの `radarRangeMeters` を編集します。初期値は10,000 mです。5,000 mにすると、同じ大きさのパネルに半分の距離までを表示します。

[設定の読み込み処理](../Game/Scene/FlightSceneLoader.cpp) · [振動の調整方法](README.md#操作)
