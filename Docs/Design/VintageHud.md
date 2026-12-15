# 飛行中の画面表示

[プレイ画面](../Images/gameplay.png)の中央は自機と目標が見えるように空け、速度や高度、任務の情報を左右に配置しています。

| 位置 | 表示内容 |
| --- | --- |
| 左右の計器 | 左に速度（km/h）、右に高度（m） |
| 右上 | 現在の任務と残りの敵機数 |
| 左下 | [レーダー](RadarMap.md)、機体の耐久力、空母攻撃時のミサイル残数や再装填状況 |
| 右下 | 使用中の入力機器に合わせた操作案内 |

[CombatHudPresenter](../../Game/UI/CombatHudPresenter.cpp) がゲームの状態に合わせて表示内容を切り替えます。位置と大きさは1920×1080を基準に調整し、画面サイズに合わせて拡縮します。

[日本語の表示文](../../Assets/UI/labels.json) · [配置と配色](../../Assets/UI/combatHud.json) · [目標表示の更新](TargetLockCombatHud.md)
