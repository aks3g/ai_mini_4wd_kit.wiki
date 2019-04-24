# AIミニ四駆ネイティブSDK
C言語（C++）ベースの開発環境を提供します。オンボード、オンチップのデバイスドライバについては実装済みで、プログラム開発者は関数の形で様々な機能を使用することが可能です。

SDKは機能ごとに分かれたヘッダファイルが用意されています。以下の表を参考にしてください

| ファイル名 | 機能 |
|:--------|:-------|
| [ai_mini4wd.h](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference_basic) | SDKの初期化関数や、デバッグ用関数を利用するときに使用します。 |
| ai_mini4wd_error.h | SDKのエラーコードが定義されています。samd51_error.hの中にもエラーコードが定義されていますが、本ファイル内でIncludeされています |
| [ai_mini4wd_hid.h](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference_hid) | スイッチ、LED関係の操作関数を利用するときに使用します |
| [ai_mini4wd_timer.h](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference_timer) | タイマコールバックの登録をするときに使用します |
| [ai_mini4wd_motor_driver.h](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference_motor_driver)| モータードライバ関連機能を利用するときに使用します |
| [ai_mini4wd_fs.h](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference_fs) | ファイルシステム（メモリカード）の機能を利用するときに使用します |
| [ai_mini4wd_sensor.h](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk_reference_sensor) | センサから情報を取得するときに使用します | 
