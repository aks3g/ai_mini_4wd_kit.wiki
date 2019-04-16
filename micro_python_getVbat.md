# Machine.getVbat
[grab()](https://github.com/aks3g/ai_mini_4wd_kit/wiki/micro_python_grab)で更新したセンサデータのうち、バッテリの電圧をmV単位で取得します。

## 定義
`def getVbat()`

## 引数
なし

## 戻り値
float - バッテリ電圧[mV]

## サンプルコード
センサデータを取得し、バッテリ電圧をプリントするサンプル

```
import mini4wd

m=mini4wd.Machine()

m.grab()
print (str(m.getVbat()))

m.setDuty(128)
cnt = 0
while cnt < 52:
    cnt = cnt + 1
    m.grab()

print (str(m.getVbat()))

m.setDuty(255)
cnt = 0
while cnt < 52:
    cnt = cnt + 1
    m.grab()

print (str(m.getVbat()))

```

