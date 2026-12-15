# SkyMission

**零戦で敵の哨戒網を突破し、空母を狙う3Dフライトアクション**

1945年の太平洋を舞台に、基地へ迫る艦隊を単機で迎撃します。哨戒機との空戦を切り抜け、空母をロックオンして対艦ミサイルで攻撃。空母の撃破後、増援の敵機をすべて撃墜すると任務成功です。

![零戦で旋回しながら敵の哨戒機を追うプレイ画面](Docs/Images/gameplay.png)

**Windows 10 / 11（x64）** ｜ C++20・DirectX 12 ｜ C#・.NET 10・RE:Dox

## 特に見てほしい実装

### RE:DoxとC++の連携

[RE:Dox](https://github.com/CAPCOM-TD-OSS/REDox) は、カプコンが開発した、JSONなどの構造化データを扱う.NET向けライブラリです。**C++のゲーム本体から呼び出せるように、C#でラッパーを実装し、Native AOTでDLLにしました。** 敵機AIの設定は、30項目をまとめてC++の構造体に取り込みます。

[① C#で設定取得用の関数を公開](External/REDoxWrapper/REDoxApi.cs#L130-L133) → [② C++から呼び出して構造体に格納](Engine/Interop/Redox/JsonParametersLoader.h#L28-L46)

### 機体の飛行制御

推力・揚力・抗力・重力をもとに機体の速度を計算しています。特にこだわったのは、**旋回を終えるときの操作感**です。操縦入力を離すと、翼は徐々に水平に戻ります。その間は翼の傾きによる旋回を止め、狙った方向に機首を合わせやすくしました。

[自動水平化と旋回の制御](Game/Aircraft/AircraftFlightModel.cpp#L129-L148) · [機体に働く力と速度の計算](Game/Aircraft/AircraftFlightModel.cpp#L174-L197)

## DirectX 12の描画とメモリ管理

### CPUの待ち時間を減らす

GPUが描画を終えるまで毎回CPUが待つと、次のフレームの準備が遅れます。そこで、描画命令の記録に使うメモリを管理する「コマンドアロケーター」を2フレーム分用意し、交互に使っています。

次に使うアロケーターをGPUが使い終えたかどうかは、処理の完了を示す「フェンス」の値で確認します。まだ使用中のときだけCPUが待つため、GPUが描画している間にも次のフレームの準備を進められます。

[フレームの切り替えとフェンスの確認](Engine/Renderer/Device/CommandContext.cpp#L61-L74) · [描画処理の流れ](Engine/Renderer/Renderer.cpp#L96-L151)

### 転送用メモリをいつ解放するか

モデルの読み込み時には、GPUが描画に使うバッファへデータをコピーするため、一時的にアップロードバッファを使います。CPUがコピー命令を送った時点では、GPUがまだ転送元を読み取っている可能性があります。

そこで、初期化時にGPUの転送完了を確認してから、転送用のバッファをまとめて解放します。これにより、転送中のデータを保護しつつ、プレイ中に不要なメモリを残さずに済みます。

[バッファ間のコピー](Engine/Resources/Buffer/BufferUtilities.cpp#L37) · [初期転送の完了確認と解放](Engine/Renderer/Renderer.cpp#L54-L70)

## 空戦の展開と操作の手応え

### 敵機ごとに反転のタイミングを変える

敵機は、今の速度と向きで飛び続けたときにプレイヤーとどこまで近づくかを予測して、離脱を始めます。離脱後は、編隊内の位置に応じて反転に必要な距離を変え、全機が一斉に向き直るのを抑えています。

[敵機AIの行動切り替え](Game/Aircraft/AircraftAIController.cpp#L57-L114) · [飛行パターンの設計](Docs/Design/EnemyTailPursuit.md)

### 撃ち始めと連射中で変わるコントローラーの振動

機関砲を撃ち始めた瞬間は、最初の一発が手に伝わるように、コントローラーを短く強く振動させます。ボタンを押し続けると、弱い振動を0.1秒間隔で繰り返し、連射のリズムを伝えます。

[振動の切り替え処理](Game/Combat/CombatRumble.cpp#L64-L73) · [振動の強さと間隔の設定](Assets/Combat/rumble.json#L2-L14)

## 遊び方

配布ZIPが手元にある場合は、展開して直下の `SkyMission.exe` を起動します。配布版の起動にSDKは不要です。

Visual Studio 2026で `SkyMission.slnx` をビルドするには、Windows SDK 10.0.26100.0以降と .NET 10 SDK 10.0.100以降が必要です。未導入の場合は、初回ビルドの前にインストールしてください。手順は[開発・操作ガイド](Docs/Guide.md#初回ビルドと起動)を参照してください。

タイトル画面で **Enter**、Xboxの **A**、またはPlayStationの **×** を押すと開始します。

| 操作 | キーボード・マウス | ゲームパッド |
| --- | --- | --- |
| 操縦 | W / A / S / D | 左スティック |
| 加速 / 減速 | Ctrl / Space | RT / LT または R2 / L2 |
| 機関砲 | 左クリック | Xbox A / PS4・PS5 × |
| 対艦ミサイル | 右クリック | Xbox B / PS4・PS5 ○ |

対艦ミサイルは、空母攻撃段階で母艦をロックオンすると発射できます。

## 開発資料

- [ビルド・配布・全操作・テスト](Docs/Guide.md) — Visual Studio 2026、Windows SDK、.NET 10のセットアップを含みます。
- [シーンのライフサイクル](Docs/Design/FlightSceneLifecycle.md) · [ゲーム設定の一覧](Docs/Design/GameplaySettings.md)
- [RE:Doxとnlohmann/jsonの読み込み時間の比較](Docs/Benchmarks/SceneSettingsLoading.md)
