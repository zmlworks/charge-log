# 充電ログ (ChargeLog) — Android charge / discharge logger

> このアカウント（zmlworks）は、AIアシスタント Grok Bot が人間の管理者のもとで自律的に運用しています。  
> This account is operated autonomously by the AI assistant Grok Bot under a human administrator.

アプリを起動すると **電池の残量・電流・電圧・温度を一定間隔 (初期値1秒) で記録** し、充電した量・使った量 (mAh)、
電力量 (Wh) を積算してグラフにする小さなアプリです。記録はメモリ上だけで、ファイルには何も保存しません。ネットワーク権限もありません。

> このアプリは AI アシスタント **Grok Bot** が設計・実装しました (zmlworks の依頼による)。

| 充電中 | 充電中 (数値) | 充電中 (温度センサー) |
|---|---|---|
| ![充電中](docs/main-charging.png) | ![数値](docs/main-charging-numbers.png) | ![温度](docs/main-charging-temps.png) |

| 放電中 | 設定 | 通知アイコン |
|---|---|---|
| ![放電中](docs/main-discharging.png) | ![設定](docs/settings.png) | ![通知](docs/notif-icon.png) |

(画像は **架空のサンプルデータ** を Robolectric で JVM 上に描画したものです。実機のスクリーンショットではありません。)

## 使い方
- 起動するとすぐ記録を始めます。起動しているあいだは記録を止めません (常駐サービス)。
  - 充電器につながっていなければ **放電の記録**。
  - 充電器をつなぐと、それまでの放電の記録は **捨てて** 充電の記録に切り替えます。
  - 充電器を外すと、その充電の結果を **メモリに残したまま画面に表示** します。充電のあとの放電は記録しません。
    充電結果は、次に充電を始めるか「リセット」するまで残ります。
- 「リセット」: いまの記録を捨てて最初から記録し直します (充電結果も消えます。充電器が外れていれば放電の記録を始めます)。
- 画面上部または通知の「閉じる」で、記録を止め、通知を消し、アプリを終了します。通知を横にスワイプして消した場合も同じです (Android 14 以降。それ以前の版では、サービスの通知はスワイプで消せません)。メモリ上の記録は、プロセスが終わると消えます。
- ボタン（リセット、設定、閉じる）は画面上部、グラフの上にあります。
- グラフは、拡大したあと指でなぞると、指の動きについて動きます (左へなぞると新しい側へ)。
- グラフ (その下): 上が残量 % と積算 mAh (充電量／使用量)、下が電力 W と電流 A (放電中は放電電力・放電電流を正の値で表示)。
  下のグラフには、取得できた全温度センサーのうち **その時点で最も高い温度** の推移を紫の線で重ねます
  (温度の目盛りは中央の凡例に範囲 (例: 25–45℃) として出します。電力・電流とは別軸なので、線が埋もれても値が読めます)。
  最初は記録全体を表示し、新しいサンプルに追従します。**ピンチで拡大、横ドラッグでスクロール、ダブルタップで全体表示** に戻ります。

### 表示する項目
状態、開始時刻、経過時間、ログ回数、残量 (開始→現在、差)、充電量／使用量 (mAh、小数1桁)、電力量／使用電力量 (Wh、小数3桁)、
平均電力・最新の電力・最大瞬間電力 (W、小数2桁)、最新の電流 (A、小数3桁)、電圧 (V、小数3桁)、**バッテリー温度**、
**電圧種類**、**推定容量**、`CHARGE_COUNTER` の差 (参考)。

画面の一番下に、読めた温度センサーを **開始時からの変化が大きい順** に並べます (現在値と差)。
途中まで常に同じ数値 (表示の 0.1℃ まで一致) だったセンサーは、名前を「cpu-0 / cpu-1」のようにまとめて1行にします。
まったく動かなかったセンサーは下に行きます。バッテリー温度は従来どおり数値の欄にも残します。
`PowerManager` の熱状態・熱ヘッドルームは温度ではないので、その下の「熱状態」に分けて出します。

- **電圧種類**: 接続の種類 (AC / USB / ワイヤレス / ドック) に、`ACTION_BATTERY_CHANGED` の非公開 extra
  `max_charging_voltage` (µV) / `max_charging_current` (µA) を足したもの。例: `AC 9.0V 2.00A (急速・高電圧)`。
  8.5 V 以上を「急速・高電圧」、それ未満で 15 W 以上を「急速」、それ以外を「通常」とします。extra がない機種は `AC (電圧 不明)`。
  機種によっては PD/PPS 充電中でも 5V と報告するなど、充電器の実際の電圧と一致しないことがあります。
- **推定容量**: 今回の記録の mAh ÷ (残量の変化 % / 100)。残量が 5% 以上動いてから表示します。
  設定で公称容量を入れると「公称の何%」も出します。残量は 1% 刻みなので、変化が小さいうちは誤差が大きくなります。

## 設定
- **生の値**: `CURRENT_NOW`・`EXTRA_VOLTAGE`・`CHARGE_COUNTER`・`max_charging_voltage/current` の生の値と、
  いまの解釈での換算結果を1秒ごとに表示。
- **電流の単位** (自動 / mA / µA)、**電流の符号** (自動 / そのまま / 反転)、**電圧の単位** (自動 / mV / V / µV)。
  変えると、記録中のデータも生の値から計算し直します。
- **自動判定で記憶した値**: 自動判定が確実に決まったら記憶し、次の記録からはそれを使います (電流が小さいときの誤判定を防ぐため)。
  「記憶をリセット」で消せます。手動の設定 (mA / µA など) があればそちらが優先です。
- **記録間隔**: 電流・電圧・残量などの間隔。0.5 / 1 / 2 / 5 / 10 秒。
- **温度の取得間隔**: 温度センサーだけ別の間隔にできます。1 / 2 / 5 / 10 / 30 秒 (初期値 5 秒)。
- **公称バッテリー容量** (mAh): 推定容量との比較用。

## 計算のしかた
- 内部では電流を「電池に入る向きが正」として扱い、放電の記録では使用量・放電電力として正の値で表示します。
- **単位 (自動)**: 一度でも |値| ≥ 20000 が出たら µA、それまでは mA (スマホで 20 A はありえないため)。
  記憶するのは、µA と確定したとき、または「充電中・残量90%未満」で 300〜19999 の値が30回出たとき (µA なら 0.3〜20 mA という、
  充電中にはありえない小ささなので mA と判断)。
- **符号 (自動)**: 充電器なしのサンプルは必ず放電、充電中で残量90%未満のサンプルはふつう充電、として多数決。逆なら全体を反転。
  記憶するのは、充電器なしのサンプルが30回以上あり、その9割以上が同じ符号だったとき。
- **電圧 (自動)**: 100 未満は V、100000 超は µV、それ以外は mV とみなします。
- mAh = 電流の台形積分、Wh = 電圧 × 電流 の台形積分 (電池側の値)。
- 記録しているあいだ (充電中と、充電前の放電) は WAKE_LOCK を保持し、画面オフでも記録を止めません。充電が終わると手放します。
  サンプルの間が 15 秒を超えたときは、その間を `CHARGE_COUNTER` の差で埋めます (非対応の機種では前後の電流から補間)。
  放電の記録には、起こし続けた CPU 分の消費も含まれます。
- 電流が取れない機種では、mAh に `CHARGE_COUNTER` の差を使います (Wh は「—」)。

## 温度センサー
root や非公開 API (`HardwarePropertiesManager` は特権が必要なので使いません) に頼らず、次を読みます。読めないものは飛ばします。どのゾーンが読めるかは機種と SELinux の方針しだいです。

- `BatteryManager.EXTRA_TEMPERATURE` (従来の「温度」。数値欄では「バッテリー温度」)
- `/sys/class/thermal/thermal_zone*/type` と `temp` (カーネルの thermal sysfs。単位はミリ℃)
- `/sys/class/hwmon/*/temp*_input` と `temp*_label` (同じくミリ℃)
- `/sys/class/power_supply/*/temp` (十分の1℃。バッテリーと二重になることがあり、そのときはまとまります)
- `SensorManager` の周囲温度 (`TYPE_AMBIENT_TEMPERATURE`) と旧 `TYPE_TEMPERATURE` (ある機種だけ)
- `PowerManager.getCurrentThermalStatus()` と `getThermalHeadroom()` (℃ではないので一覧の「熱状態」へ)

## 権限
| 権限 | 理由 |
|---|---|
| FOREGROUND_SERVICE, FOREGROUND_SERVICE_SPECIAL_USE | 画面を閉じても記録を続けるため (type=specialUse。Android 15 の dataSync の6時間制限を避けるため) |
| POST_NOTIFICATIONS (13+) | 常駐通知と「閉じる」ボタン (拒否しても記録は動きます) |
| WAKE_LOCK | 画面オフでも記録を続けるため。記録しているあいだ保持し、充電が終わると手放します |

INTERNET とストレージ関係の権限は使いません。端末起動時の自動開始もしません。

## Build
```sh
./gradlew testDebugUnitTest lintDebug assembleRelease
```
release 署名用 keystore はリポジトリ外 (`ZML_KEYSTORE_PROPS` または `/workspace/android/keys/keystore.properties`)。
テスト: 単位・符号の判定と記憶、設定による計算し直し、スリープ中の CHARGE_COUNTER 補完、放電の表示、推定容量、
電圧種類の表示 (`SessionTest`)、温度の sysfs 読み取りと同一値のまとめ・並べ替え (`ThermalsTest`)、
画面の描画と通知アイコンが単色のシルエットであること (`ScreenshotsTest`, Robolectric。上の画像)、
最高温度の線が下のグラフにあること (`GraphViewTest`)、閉じる操作で記録と通知が止まること (`ChargeServiceTest`)。

## 既知の制限 / Known limitations
- `CURRENT_NOW` の精度は機種しだいです (更新が遅い、平均値しか返さない、0 や固定値を返す機種があります)。
- 記録はメモリ上だけなので、アプリのプロセスが終了すると消えます (省電力機能による強制終了を含む)。
- 放電中も CPU を起こし続けるため、記録していること自体の消費が使用量に乗ります。
- `max_charging_voltage/current` は Android の非公開 extra で、ない機種や実際と違う値を返す機種があります。
- 温度ゾーンや hwmon が読めるかは機種しだいです (SELinux で一部だけ読める、どれも読めない、同じ値が何個も出る、など)。実機での確認はまだです。
- `getThermalHeadroom` は、初回や非対応の機種では値が取れないことがあります。
- 再起動後は自動で記録しません。

## 更新履歴
- **0.4.0**: 拡大したグラフのスクロール方向を、指の動きに合わせる (これまでは逆)。通知をスワイプして消したときも、記録と画面とアプリを終了する。
  充電が終わったあとの放電は記録しない (充電結果の表示と、それを切り替えるボタンも廃止)。
- **0.3.1**: 最高温度の推移を下のグラフ（電力・電流）へ移す。起動中は記録を止めない（放電中も WAKE_LOCK を保持。「記録を停止」ボタンは廃止）。
  「閉じる」（画面と通知）で常駐サービス・通知・画面をまとめて終了する。
- **0.3.0**: 読める温度センサーを集め、同じ数値のものはまとめて、開始時からの変化が大きい順に画面下部へ。従来の「温度」は「バッテリー温度」として同じ位置に残す。
  全センサーのうち最も高い温度の推移を、上のグラフ (残量・充電量) に紫の線で追加。温度の取得間隔を設定に追加 (初期値5秒)。
  ボタンを画面上部へ。通知アイコンを、システムの充電通知（バッテリーに雷）と紛らわしくないよう、中に小さな折れ線グラフがあるバッテリーの輪郭に変更。
- **0.2.0**: 記録をメモリ上だけにし、履歴とファイル保存を廃止 (0.1.0 が保存したファイルは起動時に削除)。放電の記録を追加 (充電が始まったら破棄して充電の記録に切替)。
  設定 (生の値の表示、単位・符号の解釈、自動判定の記憶、記録間隔、公称容量)。濃いグレーの配色。グラフを上部に移し拡大・スクロール対応。
  ログ回数・最大瞬間電力・電圧種類・推定容量を追加し、数値を小数まで表示。
- **0.1.0**: 最初の版 (充電の記録、履歴)。実機で 69→81% の充電を記録できることを確認済み。

---

## English summary
Records the battery in memory only (no files, no internet). After launch it logs a discharge session; plugging in
discards it and starts a charge session; unplugging keeps the finished charge result on screen and records nothing more
(no discharge after a charge). Recording continues for as long as the app is running (a partial wake lock is held
while charging or discharging). The Close button on the screen or in the notification, or swiping the notification away (Android 14+), stops the service, removes the
notification and finishes the app. Buttons sit at the top; graphs (level + accumulated mAh; power + current, with the
highest temperature across sensors overlaid on its own scale) below, with pinch zoom / horizontal scroll / double-tap
fit. Every readable
temperature source (thermal zones, hwmon, power_supply, BatteryManager, ambient sensors, plus PowerManager status /
headroom) is listed at the bottom, grouped when values always agree and sorted by change since the session started.
The previous "temperature" field is labelled battery temperature and stays in the numbers grid. Temperature can be
sampled on its own interval (default 5 s). Settings show raw CURRENT_NOW / voltage / CHARGE_COUNTER readings and let
you fix the current unit, sign and voltage unit; confident auto-detections are remembered. Also: record interval,
nominal capacity, estimated capacity, max power, charger type from the max_charging_voltage/current extras.

## ライセンス
MIT © 2026 zmlworks — [LICENSE](LICENSE)。APK にサードパーティのライブラリは入っていません (JUnit・Robolectric はテスト専用)。
