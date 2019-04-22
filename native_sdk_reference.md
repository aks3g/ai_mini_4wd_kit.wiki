# AIミニ四駆ネイティブSDK　関数リファレンスマニュアル
SDKで用意されている関数のリファレンスです。

## 関数一覧
基礎的な処理

| 名前 | 概要 |
|:-----|:-----|
|[aiMini4wdInitialize](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference#aimini4wdinitialize) | ライブラリの初期化 | 
|[aiMini4wdSetErrorStatus](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference#aimini4wdseterrorstatus) | エラー状態の設定 |
|[aiMini4wdGetBatteryVoltage](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference#aimini4wdgetbatteryvoltage) | バッテリ電圧の取得 |
|[aiMini4wdDebugPrintf](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference#aimini4wddebugprintf)| デバッグ用printf |
|[aiMini4wdDebugPuts](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference#aimini4wddebugputs)| デバッグ用puts |

HID処理用関数

|名前|概要|
|:----|:----|
|[aiMini4wdSetLedPattern](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference#aimini4wdsetledpattern)|点灯させるLEDをビットマップで指定する|
|[aiMini4wdClearLedPattern](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference#aimini4wdclearledpattern)|消灯させるLEDをビットマップで指定する|
|[aiMini4wdToggleLedPattern](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference#aimini4wdtoggleledpattern)|点灯/消灯を切り換えるLEDをビットマップで指定する|
|[aiMini4wdPrintLedPattern](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference#aimini4wdprintledpattern)|点灯消灯をビットマップで指定する|
|[aiMini4wdGetSwitchStatus](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference#aimini4wdgetswitchstatus)|スイッチの状態（Assert/Negate）を取得する|
|[aiMini4wdRegisterSwitchCb](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference#aimini4wdregisterswitchcb)|スイッチがおされたときに実行されるコールバック関数を登録する|
|[aiMini4wdRegisterOnStartCb](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference#aimini4wdregisteronstartcb)| 車軸が回ったときに実行されるコールバック関数の登録 |
|[aiMini4wdRegisterExtInterrupt](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference#aimini4wdregisterextinterrupt)| 赤外受光部が受光した際に実行されるコールバック関数の登録 |


-------
## aiMini4wdInitialize
ライブラリ初期化関数です

### 定義
`int aiMini4wdInitialize(uint32_t flags);`

### 説明
AIミニ四駆のネイティブSDKの機能を利用するには、まずこの関数を呼ぶ必要があります。
この関数は、内部でオンチップペリフェラルやオンボードセンサの初期化を行います。
内部でメモリカードの初期化なども行うため、初期化には2秒程度の時間がかかるケースがあります。

### 引数
1. flags : 初期化オプションをビットマップで指定します初期化オプションは以下の表をご参照ください

| name | function | value |
|:-----|:---------|------:|
|AI_MINI_4WD_INIT_FLAG_USE_DEBUG_PRINT| 外部シリアル向けデバッグ出力のON/OFF | 0x00000001 |


### 戻り値
* AI_OK - 初期化成功
* その他 - 何らかのエラー

-------
## aiMini4wdSetErrorStatus
システム側に何らかのエラーを（ユーザ側が）提示する関数です。

### 定義
`void aiMini4wdSetErrorStatus(int status);`

### 説明
AIミニ四駆キットは走行中に通信を行う手段を提供していません。
そこで、この関数を呼ぶことでステータスLED(赤色)を点滅させることでエラーが発生したことを明示できるようになります。

### 引数
1. status : エラーステータスです。0以外の値を与える事で、ユーザプログラム側でエラーが発生したことをシステム側に伝えます。

### 戻り値
なし

-------
## aiMini4wdGetBatteryVoltage
バッテリ電圧を取得する関数です

### 定義
`int aiMini4wdGetBatteryVoltage(float *voltage_mV);`

### 説明
AIミニ四駆キットで計測したバッテリ電圧をmV単位で返します。

### 引数
1. voltage_mV: 計測されたバッテリ電圧を格納するためのポインタ

### 戻り値
* AI_OK - 成功
* その他 - 何らかのエラー

-------
## aiMini4wdDebugPrintf
デバッグ用printf 

### 定義
`int aiMini4wdDebugPrintf(const char *format, ...);`

### 説明
AIミニ四駆キットの外部シリアルに対してデバッグプリントを出すためのprintf関数です。この関数を使用するためには、aiMini4wdInitialize()で初期化を行う際に、AI_MINI_4WD_INIT_FLAG_USE_DEBUG_PRINTを指定しておく必要があります。


### 引数
1. printf形式の書式付文字列

### 戻り値
* 出力した文字列数

-------
## aiMini4wdDebugPuts
デバッグ文字列の出力関数

### 定義
`int aiMini4wdDebugPuts(const char *str, size_t len);`

### 説明
外部シリアルに対してデバッグ出力を出します。文字列と、その長さを指定して出力するため、NULL終端は必要ありません。

### 引数
1. str - 文字列が入った配列
2. len - 文字列長

### 戻り値
* AI_OK - 成功