 - [はじめに](#anchor_hajimeni)
 - [ハード構成](#anchor_hard)
 - [組み込みにおけるPythonの話](#anchor_embpy)
 - [開発環境の構築](#anchor_dev)
 - [チュートリアル - どこでもスイッチの要素技術](#anchor_tutorial)
   - [LEDチカ](#anchor_tutorial_ltika)
   - [スイッチの検出-1](#anchor_tutorial_sw1)
   - [スイッチの検出-2(割り込みを使う)](#anchor_tutorial_sw2)
   - [ロータリーエンコーダについて（原理のみ）](#anchor_tutorial_re)
   - [有機ELディスプレイ - SSD1306を制御する](#anchor_tutorial_oled)
   - [ストリーム関連(テキストIO)](#anchor_tutorial_streamio)
     - [テキストファイルの書きこみ](#anchor_tutorial_streamio_write)
     - [テキストファイルの読み込み](#anchor_tutorial_streamio_read)
     - [テキストファイルのjsonと組み合わせ](#anchor_tutorial_streamio_json)
   - [タイマー関連](#anchor_tutorial_timer)
     - [タイマー ONESHOT, 定期処理](#anchor_tutorial_timer_general)
     - [タイマーを停止する](#anchor_tutorial_timer_deinit)
   - [Wi-Fi関連](#anchor_tutorial_wifi)
     - [アクセスポイントへの接続](#anchor_tutorial_wifi_ap)
     - [HTTP通信](#anchor_tutorial_wifi_http)
     - [IFTTTへのリクエスト](#anchor_tutorial_wifi_ifttt)
   - [並行処理](#anchor_tutorial_thread)
   - [ソケット通信](#anchor_tutorial_socket)
 - [参考－その他の機能](#anchor_extra)
   - [bluetooth](#anchor_extra_ble)
     - [温度センサーのサンプルコードの動作方法](#anchor_extra_ble_sample)
     - [温度センサーのサンプルコードの確認方法](#anchor_extra_ble_confirm)


---
---

<a id="anchor_hajimeni"></a>

# はじめに

- どこでもスイッチ(WebhooksBoard)について説明します。
- 説明する内容は、目次に記載しています。


---
---

<a id="anchor_hard"></a>

# ハード構成

以下のモジュールが搭載されています。

![zentai](https://user-images.githubusercontent.com/59393206/80809269-48587e80-8bfc-11ea-9f81-c9c67a7acb47.PNG)


| 番号  |  項目名              | 内容                                         |  備考  |
| ----  | ----                 | ---- | ---- |
| 1     | ESP32DevBoard        | ESP32-D0WDを搭載した<br>Wi-Fi + BLEモジュール    | 特徴<br><br>- 低消費電力の32 bit デュアルコアMCUを搭載<br>- クロックを調整可能（80 MHz ~ 240 MHz）<br>- 12 bit SAR A/Dコンバータを搭載<br>- TCP/IPのプロトコルスタックを搭載<br>- (H)SPI、UART、I2C、I2S、PWM、GPIOなどさまざまなインターフェースを搭載             |
| 2     | スイッチx5           | 物理スイッチおよびロータリーエンコーダスイッチ| -            |
| 3     | ロータリーエンコーダ | 回転操作用                                   | 動作確認用のコードのみ付属             |
| 4     | LEDx3                | 3色のRGB                                    | -             |
| 5     | ディスプレイ         | 128x64dotの単色有機ELディスプレイ            | -             |
| 6     | 電池ケース           | 006P型 9V電池で動作                          | -             |
| 7     | スライドスイッチx1   | 電源のON/OFFに使用します                    | USB接続時は、必ずOFFにしてください            |


---
---

<a id="anchor_embpy"></a>

# 組み込みにおけるPythonの話

- MicroPython
  - [公式](https://micropython.org/)
```
MicroPythonは各モジュールにPythonの機能のサブセットを実装しています。
拡張性を容易にするために、標準の Python モジュールの MicroPython 版には通常、 
u ("micro")接頭辞が付いています。
特定の MicroPython の亜種またはポートには、(リソースの制約またはその他の制限のために)
この一般的なドキュメンテーションに記載されている機能/関数がサポートされていないことがあります。
```
  - [クイックリファレンス](https://micropython-docs-ja.readthedocs.io/ja/latest/esp32/quickref.html)
  - [ESP32用MicroPythonポーティング](https://github.com/micropython/micropython/tree/master/ports/esp32)
    - ！！！ハード仕様とポーティングは完全一致でないため、注意！！！
      - [メモ]ADCを例に説明
- CircuitPython 
```
CircuitPython[5]はMicroPythonから派生した、
教育および初心者向けのオープンソースのプログラミング言語である。
CircuitPythonは、Adafruit Industriesが開発を支援しており、
Python 3プログラミング言語のC言語によるソフトウェア実装である。
[3] 数種類の現行のマイクロコントローラに移植されている。
```


---
---

<a id="anchor_dev"></a>

# 開発環境の構築

- 本ファームは、MicroPythonで作成されています。
  - MicroPythonでの実装について説明します。
  - ※C言語(FreeRTOS)でも作成しましたが、今回はパスします
- 開発環境は、VSCodeで行います
  - windows, macともokです
  - 開発環境の構築は、[ここ](https://qiita.com/kotaproj/items/b53006aef9d04053a5ee)にまとめました
    - [メモ]環境の構築は、qiitaで記載した記事をベースに説明



---
---

<a id="anchor_tutorial"></a>

# チュートリアル - どこでもスイッチの要素技術

- 各モジュールごとに、コードを書きながら動作を確認します

---

<a id="anchor_tutorial_ltika"></a>

## LEDチカ

- GPIOの出力を使って、LEDの点灯/消灯を制御する
  - ポイント
    - ハードの接続を確認する
      - 赤LED : 27
      - 緑LED : 26
      - 青LED : 13
    - GPIOのPINモジュールをインポートする
      - from machine import Pin
    - GPIOの出力ピンの設定
      - led = Pin(27, Pin.OUT)
    - 点灯/消灯する
      - led.on() - 点灯
      - led.off() - 点灯
- サンプルコード
```
from machine import Pin

led = Pin(27, Pin.OUT)

# LED ON
led.value(1)
# LED OFF
led.value(0)

# 別の書き方
# LED ON
led.on()
# LED OFF
led.off()
```

---

<a id="anchor_tutorial_sw1"></a>

## スイッチの検出-1

- GPIOの入力を使って、スイッチの押下を検出する
  - ポイント
    - ハードの接続を確認する
      - スイッチ1 : 15 (外部プルアップ抵抗あり)
      - スイッチ2 : 25 (外部プルアップ抵抗あり)
      - スイッチ3 : 14 (外部プルアップ抵抗あり)
      - スイッチ4 : 32 (外部プルアップ抵抗なし)
      - スイッチ5 : 34 (外部プルアップ抵抗なし)
        - ※プルアップ抵抗ができないピンが存在する
          - https://qiita.com/no_clock/items/a3bc8a9816534cf8c930
        - PIN32は、DeepSleepの解除ピンとして使える
    - GPIOのPINモジュールをインポートする
      - from machine import Pin
    - GPIOの入力ピンの設定
      - btn = Pin(15, Pin.IN, Pin.PULL_UP)
      - btn = Pin(32, Pin.IN)
    - 状態を取得する
      - btn.value() - 0 or 1
- サンプルコード
```
from machine import Pin

# GPIO INPUT
# btn = Pin(15, Pin.IN)

# GPIO INPUT - プルアップ
btn = Pin(15, Pin.IN, Pin.PULL_UP)

# GPIO INPUT - プルダウン
# btn = Pin(15, Pin.IN, Pin.PULL_DOWN)

# 状態の取得
btn.value()
# -> 0 or 1
```

---

<a id="anchor_tutorial_sw2"></a>

## スイッチの検出-2(割り込みを使う)

- GPIOの入力割り込みを使って、スイッチの押下を検出する
  - ポイント
    - ハードの接続を確認する
      - スイッチ1 : 15 (外部プルアップ抵抗あり)
      - スイッチ2 : 25 (外部プルアップ抵抗あり)
      - スイッチ3 : 14 (外部プルアップ抵抗あり)
      - スイッチ4 : 32 (外部プルアップ抵抗なし)
      - スイッチ5 : 34 (外部プルアップ抵抗なし)
    - GPIOのPINモジュールをインポートする
      - from machine import Pin
    - コールバック関数を準備する
      - 割り込みを検出した際にコールされる関数
      - サンプルコード - def irq_callbak()を参照
    - GPIOの入力ピンの設定
      - btn = Pin(15, Pin.IN, Pin.PULL_UP)
      - btn = Pin(32, Pin.IN)
    - 割り込みの設定を行う
      - btn.irq(trigger=Pin.IRQ_RISING, handler=irq_callback)
- サンプルコード
```
from machine import Pin

irq_count = 0

# 割り込み発生時にコールされる
# 引数のpinにて、設定したピンの状態取得可能
def irq_callback(p):
    global irq_count
    irq_count += 1

# pin27をinput設定
btn = Pin(15, Pin.IN, Pin.PULL_UP)

# pin27に対し、立ち上がりに検出時irq_callback()がコールされる
btn.irq(trigger=Pin.IRQ_RISING, handler=irq_callback)
```

---

<a id="anchor_tutorial_re"></a>

## ロータリーエンコーダについて（原理のみ）

- データシートをチェックする
  - https://tech.alpsalpine.com/prod/j/html/encoder/incremental/ec11/ec11e15244b2.html
- ポイント
  - ハードの接続を確認する
    - A相 : 17
    - B相 : 16
  - PIN設定および割り込み設定を行う
    - self._pin_a = Pin(pin_a, Pin.IN, Pin.PULL_UP)
    - self._pin_b = Pin(pin_b, Pin.IN, Pin.PULL_UP)
    - self._pin_a.irq(trigger=Pin.IRQ_RISING | Pin.IRQ_FALLING, handler=self._tick)
    - self._pin_b.irq(trigger=Pin.IRQ_RISING | Pin.IRQ_FALLING, handler=self._tick)
  - tick()にて、状態取得し、回転を検出する
  - サンプルは、rotary_enc.pyおよびre.pyにて実装しています


---

<a id="anchor_tutorial_oled"></a>

## 有機ELディスプレイ - SSD1306を制御する

- 文字列を表示させる
  - ポイント
    - SSD1306は電子工作では、よく使われるデバイス
    - adafruitにてライブラリが公開されている
      - https://github.com/adafruit/micropython-adafruit-ssd1306
    - ssd1306.pyを配置する
    - ハードの接続を確認する
      - SCL : 22
      - SDA : 21
    - 必要なモジュールをインポートする
      - import machine
      - import ssd1306
    - 必要なモジュールの初期化
      - i2c = machine.I2C(scl=machine.Pin(PIN_SCL), sda=machine.Pin(PIN_SDA))
      - oled = ssd1306.SSD1306_I2C(128, 64, i2c)
    - 描画処理
      - oled.fill(0)
      - oled.text('hello', 0, 0)
      - oled.text('world', 0, 10)
      - oled.show()
- サンプルコード
```
import machine
import ssd1306

PIN_SCL = 22
PIN_SDA = 21

i2c = machine.I2C(scl=machine.Pin(PIN_SCL), sda=machine.Pin(PIN_SDA))
oled = ssd1306.SSD1306_I2C(128, 64, i2c)

oled.fill(0)
oled.text('hello', 0, 0)
oled.text('world', 0, 10)
oled.show()
```


---

<a id="anchor_tutorial_streamio"></a>

## ストリーム関連(テキストIO)

- streamIOを使って、ファイルの読み書きを行う。
- 

<a id="anchor_tutorial_streamio_write"></a>

### テキストファイルの書きこみ

```
import uio as io

SETTINGS_TXT = "settings.txt"
mojiretu = "0123456789abcdef"

f = io.open(SETTINGS_TXT, "w")
f.write(mojiretu)
# ->16
f.close()

```


<a id="anchor_tutorial_streamio_read"></a>

## テキストファイルの読み込み

```
import uio as io

SETTINGS_TXT = "settings.txt"

f = io.open(SETTINGS_TXT, "r")
yomidasi = f.read()
f.close()

print(yomidasi)
# ->"0123456789abcdef"

```

<a id="anchor_tutorial_streamio_json"></a>

## テキストファイルのjsonと組み合わせ

```
import uio as io
import ujson as json

SETTINGS_TXT = "settings.txt"
wt_dict = {
    "key1": "value1",
    "key2": "value2",
    "key3": "value3",
}

f = io.open(SETTINGS_TXT, "w")
f.write(json.dumps(wt_dict))
f.close()

f = io.open(SETTINGS_TXT, "r")
rd_dict = json.loads( f.read() )
f.close()
print(rd_dict)
# ->{'key2': 'value2', 'key3': 'value3', 'key1': 'value1'}

```

---


<a id="anchor_tutorial_timer"></a>

## タイマー関連

- ESP32には、タイマーモジュールが搭載されています

---

<a id="anchor_tutorial_timer_general"></a>

### タイマー ONESHOT, 定期処理

- SSIDおよびPASSは、各自の環境に合わせ変更が必要です。

- サンプルコード
```
import machine
import time

TIMER_ID = 0


def tmr_callbak(t):
    print("call tmr_callbak")

tmr = machine.Timer(TIMER_ID)


# 3秒後(3000msec)、1回だけtmr_callbak()がコールされる
tmr.init(period=3000, mode=machine.Timer.ONE_SHOT, callback=tmr_callbak)

# このスリープの間にコールされる
time.sleep(5)
# ->"call tmr_callbak"


# 3秒毎(3000msec)に、tmr_callbak()がコールされる
tmr.init(period=3000, mode=machine.Timer.PERIODIC, callback=tmr_callbak)

# このスリープの間にコールされる
time.sleep(10)
# ->"call tmr_callbak"
# ->"call tmr_callbak"
# ->"call tmr_callbak"
```


<a id="anchor_tutorial_timer_deinit"></a>

### タイマーを停止する

- urequestモジュールを使用する。
- ※WiFiに接続している前提で記載します。
  - サンプルコード - HTTP GETメソッド
```
tmr.deinit()
```

---




<a id="anchor_tutorial_wifi"></a>

## Wi-Fi関連

- ESP32には、Wi-Fiモジュールが搭載されています

---

<a id="anchor_tutorial_wifi_ap"></a>

### アクセスポイントへの接続

- SSIDおよびPASSは、各自の環境に合わせ変更が必要です。

- サンプルコード
```
import network
import time

# 接続するアクセスポイント情報
SSID = "XXXXXXXXXXXXX"
PASS = "XXXXXXXXXXXXX"

def do_connect():

    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    if not wlan.isconnected():
        print('connecting to network...')
        wlan.connect(SSID, PASS)
        while not wlan.isconnected():
            time.sleep(1)
    print('network config:', wlan.ifconfig())

    return


do_connect()
```
- 実行結果

```
>>> import sample_wifi000
I (18060) wifi: wifi driver task: 3ffd2bcc, prio:23, stack:3584, core=0
略
I (36952) wifi: STA_START
connecting to network...
I (37072) wifi: new:<1,0>, old:<1,0>, ap:<255,255>, sta:<1,0>, prof:1
略

I (37962) network: CONNECTED
I (38742) tcpip_adapter: sta ip: 192.168.11.26, mask: 255.255.255.0, gw: 192.168.11.1
I (38742) network: GOT_IP
network config: ('192.168.11.26', '255.255.255.0', '192.168.11.1', '192.168.11.1')
>>>
```


---

<a id="anchor_tutorial_wifi_http"></a>

### HTTP通信

- urequestモジュールを使用する。
- ※WiFiに接続している前提で記載します。
  - サンプルコード - HTTP GETメソッド
```
import urequests as requests

url = "https://www.example.com/"

response = requests.get(url)
print(response.text)
response.close()
```
  - 実行結果 - HTTP GETメソッド

```
>>> import sample_wifi000
略

>>> import sample_urequests000
<!doctype html>
<html>
略
</html>
```
- POSTを指定すると、POSTメソッドで送信されます


---

<a id="anchor_tutorial_wifi_ifttt"></a>

### IFTTTへのリクエスト

- MY_KEYには、webhooks用のtokenを設定します。
  - IFTTTサイトより確認できます
  - スタートガイド参照

```
import urequests as requests
import time

SSID = "xxxxxxxxx"  # アクセスポイントのSSID
PASSWORD = "xxxxxxxxx" # アクセスポイントのパスワード
MY_KEY = "xxxxxxxxx" #IFTTT - webhooks - tokenを指定
EVENT_ID = "xxxxxxxxx" # 登録したwebhooksのイベント名を指定

def do_connect():

    import network
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    if not wlan.isconnected():
        print('connecting to network...')
        wlan.connect(SSID, PASSWORD)
        while not wlan.isconnected():
            pass
            time.sleep(1)
    print('network config:', wlan.ifconfig())



# IFTTT_Webhook
def ifttt_webhook(eventid):

    # valueに載せる情報
    payload = "value1="
    payload += "dummy1"
    payload += "&value2="
    payload += "dummy2"
    payload += "&value3="
    payload += "dummy3"

    url = "http://maker.ifttt.com/trigger/" + eventid + "/with/key/" + MY_KEY

    response = requests.post(url, headers={"Content-Type": "application/x-www-form-urlencoded"}, data=payload)
    # value指定が不要な場合は↓でok
    # response = requests.post(url)

    response.close()

# wifiへの接続
do_connect()

# ifttt-webhooksへのトリガー
ifttt_webhook(EVENT_ID)
```

---

<a id="anchor_tutorial_thread"></a>

## 並行処理

- MicroPythonには、threadingはありません。
  - 低水準APIの_threadを使用します。
- 以下が簡単な例です
```
import _thread
import time

def dummy_func():
    count = 0
    while True:
        print("call dummy_func", count)
        count += 1
        time.sleep(1)


_thread.start_new_thread(dummy_func, ())

# ->call dummy_func 0
# ->call dummy_func 1
# ->call dummy_func 2
# ->call dummy_func 3
```
---

<a id="anchor_tutorial_socket"></a>

## ソケット通信

- Queueが存在しないので、socket通信を使用しています。
- サンプルコード
```
import _thread
from usocket import socket, AF_INET, SOCK_DGRAM
import time

HOST = ""
ADDR = '127.0.0.1'
PORT = 50001
RCV_BUF_SIZE = 1024

def rcv_func():
    s = socket(AF_INET, SOCK_DGRAM)
    s.bind((HOST, PORT))

    while True:
        msg, address = s.recvfrom(RCV_BUF_SIZE)
        print("rcv_func : ", msg, address)

    s.close()


def snd_func():
    s = socket(AF_INET, SOCK_DGRAM)

    for i in range(3):
        send_data = "send " + str(i)
        s.sendto(send_data.encode(), (ADDR, PORT))
        time.sleep(1)

    s.close()

_thread.start_new_thread(rcv_func, ())
time.sleep(1)
_thread.start_new_thread(snd_func, ())
```
- 実行結果
```
>>> import thread_socket
I (7310) modsocket: Initializing
>>> rcv_func :  b'send 0' ('127.0.0.1', 61289)
rcv_func :  b'send 1' ('127.0.0.1', 61289)
rcv_func :  b'send 2' ('127.0.0.1', 61289)
```



---
---

<a id="anchor_extra"></a>

# 参考－その他の機能

- どこでもスイッチで使われていませんが、以下の機能も確認できます。

---

<a id="anchor_extra_ble"></a>

## bluetooth

<a id="anchor_extra_ble_sample"></a>

### 温度センサーのサンプルコードの動作方法

- 温度センサーのサンプルは、ESP32がセンサーとなりbluetooth接続にて、温度を返します
  - ※どこでもスイッチには、温度センサーが搭載されていないため、ランダムな値を返します
- サンプルコードは、[MicroPython-bluetooth](https://github.com/micropython/micropython/tree/master/examples/bluetooth)を参照してください。
  - 下記のファイルを作業フォルダに配置します
    - ble_advertising.py 
    - ble_temperature.py 
    - ble_temperature_central.py 
    - ble_uart_peripheral.py 
    - ble_uart_repl.py 
  - ESP32上に上記のファイルをUploadします
  - 以下を入力し実行します

```
>>> exec(open('ble_temperature.py').read())
I (7010) BTDM_INIT: BT controller compile version [a482cda]
I (14661) system_api: Base MAC address is not set, read default base MAC address from BLK0 of EFUSE
I (14791) phy: phy_version: 4102, 2fa7a43, Jul 15 2019, 13:06:06, 0, 0
```

上記にて、bluetoothセンサーデバイスとしての準備ができました


<a id="anchor_extra_ble_confirm"></a>

### 温度センサーのサンプルコードの確認方法

- 確認は、iOSアプリケーションの[BLE Scanner](https://apps.apple.com/jp/app/ble-scanner-4-0/id1221763603)を使用します
  - 本アプリをインストール後、起動します
- bluetoothが正しく動作していれば、"ESP32"という名前で見えます
  - ![ble001](https://user-images.githubusercontent.com/59393206/81467270-a5fb5500-9212-11ea-970f-1893c4ef35c9.PNG)
  - "Connect"をタップします
- ESP32の状態を確認できます
  - ![ble002](https://user-images.githubusercontent.com/59393206/81467271-a85daf00-9212-11ea-8dc0-5770ac0cd27d.PNG)
  - "mpy-temp"がデバイス名として認識しています
    - "mpy-temp"は、"ble_temperature.py"にて、初期化時に指定している名称です
  - Serveiceをタップします
- サービスの詳細が表示されます
  - ![ble003](https://user-images.githubusercontent.com/59393206/81467274-ab589f80-9212-11ea-922b-42449b5c7c17.PNG)
  - Updatingをタップします
- 定期的に温度値（実際はランダムな値）が表示されます
  - ![ble004](https://user-images.githubusercontent.com/59393206/81467276-adbaf980-9212-11ea-9053-d64b2bc747c1.PNG)

---