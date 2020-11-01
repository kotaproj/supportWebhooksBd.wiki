# ピン割り当て表



|  シルク       | コネクタ |  接続先  |  備考  |
| ----         | ---- | ---- | ---- |
| GND          | J1   | GND                              | -             |
| NC           | J1   | -                                | -             |
| VN           | J1   | -                                | -             |
| 35           | J1   | スイッチ1                         | 外部プルアップ |
| 33           | J1   | スイッチ2                         | 外部プルアップ |
| 34           | J1   | スイッチ5                         | 外部プルアップ |
| TMS          | J1   | -                                | -             |
| NC           | J1   | -                                | -             |
| SD2          | J1   | -                                | -             |
| CMD          | J1   | -                                | -             |
| RST          | J2   | -                                | -             |
| VP           | J2   | -                                | -             |
| 26           | J2   | LED - GREEN                      | -             |
| 18           | J2   | スイッチ8                         | 内部プルアップ |
| 19           | J2   | スイッチ3                         | 内部プルアップ |
| 23           | J2   | スイッチ7                         | 内部プルアップ |
| 5            | J2   | スイッチ9                         | 内部プルアップ |
| 3V3          | J2   | 内部電源3.3V                      | -             |
| TCK          | J2   | -                                | -             |
| SD3          | J2   | -                                | -             |
| TXD          | J5   | 拡張ピンヘッダ用                   | -             |
| RXD          | J5   | 拡張ピンヘッダ用                   | -             |
| 22           | J5   | I2C - SCL                        | -             |
| 21           | J5   | I2C - SDA                        | -             |
| 17           | J5   | -                                | システムピンのため未使用        |
| 16           | J5   | -                                | システムピンのため未使用        |
| GND          | J5   | GND                              | -             |
| 5V           | J5   | USB - 5V(電池接続時は、9V扱い)     |              |
| TD0          | J5   | -                                | -             |
| SD0          | J5   | -                                | -             |
| GND          | J7   | GND                              | -             |
| 27           | J7   | LED - RED                        | -             |
| 25           | J7   | LED - BLUE                       | -             |
| 32           | J7   | スイッチ4                         | 外部プルアップ |
| TDI          | J7   | -                                | -             |
| 4            | J7   | ロータリーエンコーダA相            | -             |
| 0            | J7   | 拡張ピンヘッダ用                   | -             |
| 2            | J7   | ロータリーエンコーダB相            | -             |
| SD1          | J7   | -                                | -             |
| CLK          | J7   | -                                | -             |





# 回路図

## コネクタ部

![image](https://user-images.githubusercontent.com/59393206/97795144-e8dc3980-1c45-11eb-8ff1-0262fc715b00.png)

## スイッチ１～４、７～９

![image](https://user-images.githubusercontent.com/59393206/97795150-07423500-1c46-11eb-8e31-9a216da24dcc.png)


## ロータリーエンコーダ

![image](https://user-images.githubusercontent.com/59393206/97795165-2e006b80-1c46-11eb-8e3f-be1894d1b5a3.png)

## LED、表示デバイス

![image](https://user-images.githubusercontent.com/59393206/97795383-e3342300-1c48-11eb-8669-16815d95352d.png)

## 電源周り、拡張用ピンヘッダ

![image](https://user-images.githubusercontent.com/59393206/97795366-b253ee00-1c48-11eb-8d47-64559395a5d7.png)

