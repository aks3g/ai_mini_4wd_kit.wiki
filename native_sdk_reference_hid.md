# HID処理用関数
## 定数一覧

## 型定義一覧

## 関数名一覧

|名前|概要|
|:----|:----|
|[aiMini4wdSetLedPattern](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference_hid#aimini4wdsetledpattern)|点灯させるLEDをビットマップで指定する|
|[aiMini4wdClearLedPattern](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference_hid#aimini4wdclearledpattern)|消灯させるLEDをビットマップで指定する|
|[aiMini4wdToggleLedPattern](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference_hid#aimini4wdtoggleledpattern)|点灯/消灯を切り換えるLEDをビットマップで指定する|
|[aiMini4wdPrintLedPattern](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference#aimini4wdprintledpattern)|点灯消灯をビットマップで指定する|
|[aiMini4wdGetSwitchStatus](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference_hid#aimini4wdgetswitchstatus)|スイッチの状態（Assert/Negate）を取得する|
|[aiMini4wdRegisterSwitchCb](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference_hid#aimini4wdregisterswitchcb)|スイッチがおされたときに実行されるコールバック関数を登録する|
|[aiMini4wdRegisterOnStartCb](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference_hid#aimini4wdregisteronstartcb)| 車軸が回ったときに実行されるコールバック関数の登録 |
|[aiMini4wdRegisterExtInterrupt](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference_hid#aimini4wdregisterextinterrupt)| 赤外受光部が受光した際に実行されるコールバック関数の登録 |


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
