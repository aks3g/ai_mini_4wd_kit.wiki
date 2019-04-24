# AIミニ四駆キットSDKドキュメント

AIミニ四駆キットに用意されたSDKに対するドキュメントです。SDKは大きく2つに分かれており、1つはC言語ネイティブな開発をサポートするためのライブラリ群、もう1つはmicro Pythonが移植された環境でミニ四駆を制御する為のメソッドを提供するクラスです。

## [ネイティブSDK](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk)
C言語（C++）での開発を前提としたSDKの事を便宜上ネイティブSDKと称します。
ネイティブSDKでは
* スイッチやLEDといったHIDデバイスの制御
* オンボードセンサから得られる値の提供
* モータードライバの操作
* タイマーの操作
* ファイルシステム
等を提供しています。詳しくは、[ネイティブSDK](https://github.com/aks3g/ai_mini_4wd_kit/wiki/native_sdk)のページをご覧ください。

## [Micro Python for AIミニ四駆Kit](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python)
AIミニ四駆キットは、開発環境の1つとしてネイティブSDKを用いてポーティングされたmicro Python環境を提供しています。
ネイティブSDKで提供されている機能の多くをmicro Python上で使用することが出来ます。

詳しくは、[micro Python ポーティング](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python)のページをご覧ください。
