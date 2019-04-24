# Timer処理用関数
## 定数一覧

## 型定義一覧

|名前|概要|
|:----|:----|
|[AiMini4wdTimerCallback](#AiMini4wdTimerCallback)| 周期処理のためのコールバック関数 |

## 関数名一覧

|名前|概要|
|:----|:----|
|[aiMini4wdTimerRegister10msCallback](#aiMini4wdTimerRegister10msCallback)|10ms毎の処理を行うコールバック関数を登録|
|[aiMini4WdTimerRegister100msCallback](#aiMini4WdTimerRegister100msCallback)|100ms毎の処理を行うコールバック関数を登録|
|[aiMini4WdTimerGetSystemtick](#aiMini4WdTimerGetSystemtick)|システム側でカウントしているミリ秒単位のカウンタの値を取得|

-------
# 型定義
## AiMini4wdTimerCallback
### 定義
関数ポインタ
`typedef void (*AiMini4wdTimerCallback)(void);`

### 概要
周期ごとの処理を記述したコールバック関数の定義

### 引数
なし

### 戻り値
なし

-------
# 関数定義
## aiMini4wdTimerRegister10msCallback
10ms毎の処理を登録する

### 定義
`int aiMini4wdTimerRegister10msCallback(AiMini4wdTimerCallback cb);`

### 説明
AIミニ四駆キットSDKではユーザに対して定期的な処理を提供するために、コールバック関数の登録方法を提供しています。
周期的な処理をコールバック関数として登録することで、10ms毎に同じ処理をコールさせることが出来ます。

### 引数
1. cb: 周期的に実行したい内容を記述した関数へのポインタ

### 戻り値
* AI_OK - 初期化成功
* その他 - 何らかのエラー

------
## aiMini4wdTimerRegister100msCallback
100ms毎の処理を登録する

### 定義
`int aiMini4wdTimerRegister100msCallback(AiMini4wdTimerCallback cb);`

### 説明
AIミニ四駆キットSDKではユーザに対して定期的な処理を提供するために、コールバック関数の登録方法を提供しています。
周期的な処理をコールバック関数として登録することで、100ms毎に同じ処理をコールさせることが出来ます。

### 引数
1. cb: 周期的に実行したい内容を記述した関数へのポインタ

### 戻り値
* AI_OK - 初期化成功
* その他 - 何らかのエラー

------
## aiMini4WdTimerGetSystemtick
SDK側でカウントしている起動時からの時間を取得

### 定義
`uint32_t aiMini4WdTimerGetSystemtick(void);`

### 説明
SDK側のタイマーでカウントしている、起動時からの時間情報をミリ秒単位で取得します。

### 引数
なし

### 戻り値
* 起動時からの時間（ミリ秒単位）
