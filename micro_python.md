# Micro Python リファレンス for AIミニ四駆キット

Micro Pythonのコードから使用する特殊なモジュールについて解説します。Micro Python標準のarrayやmath等は使用可能です。詳しいリファレンスは[本家](https://docs.micropython.org/en/latest/library/index.html#python-standard-libraries-and-micro-libraries)をご参照ください。
時間に関するモジュール(utime等）は現時点ではサポートされておらず、マシンの制御タイミングを生成する為には後述するMachineクラスが持つセンサー同期メソッドを利用することを強く推奨しています。

## 標準出力
micro Pythonスクリプト内でprint 関数を用いて標準出力を行った場合、メモリカード内にLOGxxx.txt(xxxは通し番号)というログファイルが生成され、その中に記録されます。

ログファイルは、定期的に（512Byteごとに）書き込みが実施され、スクリプト実行が終了した時点でファイルがCloseされます。

## mini4wd　モジュール
mini4wd モジュールは、ミニ四駆をPythonのコードで制御することを目的としたモジュールです。
このモジュールは、[Machineクラス](https://github.com/aks3g/ai_mini_4wd_kit/wiki/machine_class)というミニ四駆を操作するためのクラスを提供します。

### Machineクラスメソッド一覧
| メソッド名 | 概要 | 
|:-----------|:------------|
| [led](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_led) | オンボードLEDを点灯/消灯する |
| [sw](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_sw) | オンボードスイッチの操作を行う |
| [setDuty](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_setDuty)| モータードライバへの指令値を設定する |
| [setRpm](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_setRpm) | PID制御でタイヤの回転数を制御するときの目標値を回転数で設定する |
| [setSpeed](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_setSpeed) | PID制御でタイヤの回転数を制御するときの目標値を時速で設定する |
| [setTireSize](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_setTireSize) | マシンのタイヤサイズを設定する |
| [setGainKp](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_setGainKp) | PID制御の比例ゲインを設定 |
| [setGainKi](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_setGainKi) | PID制御の積分ゲインを設定 |
| [setGainKd](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_setGainKd) | PID制御の微分ゲインを設定 |
| [grab](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_grab) | 次のセンサデータが来るまで待って、新しいセンサデータを使えるようにする |
| [getAx](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_getAx) | X軸加速度の値を取得 |
| [getAy](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_getAy) | Y軸加速度の値を取得 |
| [getAz](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_getAz) | Z軸加速度の値を取得 |
| [getRoll](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_getRoll) | Roll方向の角速度の値を取得 |
| [getPitch](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_getPitch) | Pitch方向の角速度の値を取得 |
| [getYaw](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_getYaw) | Yaw方向の角速度の値を取得 |
| [getSpeed](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_getSpeed) | 現在のミニ四駆の走行速度を時速で返します |
| [getRpm](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_getRpm) | 車軸の回転数をrpmで返します |
| [getVbat](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_getVbat) | バッテリ電圧をmV単位で返します |
| [getMotorCurrent](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_getMotorCurrent) | モーターに供給されている電流値をmA単位で返します |
| [waitIntTrig](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_waitIntTrig) | 車軸が回転するまでブロッキングで待ちます |
| [waitExtTrig](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_waitExtTrig)  | 光センサが受光するまでブロッキングで待ちます |
| [checkExtTrig](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_checkExtTrig)  | 光センサが受講したかどうかをチェックします |


