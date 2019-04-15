# Machine.led
オンボードLEDを操作するためのメソッドです。LEDは4つ用意されています。

## 定義
`def led(pattern)`

## 引数
1. pattern - LEDのテントパタンをビットマップで指定

## 戻り値
なし

## サンプルコード
LEDの0番と2番を点灯させるサンプルです

```
import mini4wd

m=mini4wd.Machine()
m.led(0x5)

while True:
```

