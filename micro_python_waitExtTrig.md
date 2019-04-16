# Machine.waitIntTrig
赤外光受光部が光を受けるまでブロッキングで待つメソッドです。
マシンにリモートで何らかの指示を与えるときに便利です。

## 定義
`def waitExtTrig()`

## 引数
なし

## 戻り値
なし

## サンプルコード
走り始めてから、受光部が受光するとマシンが止まるサンプルです

```
import mini4wd

m=mini4wd.Machine()
m.setTireSize(31)

m.setSpeed(10)
m.waitExtTrig()
m.setDuty(0)

```

