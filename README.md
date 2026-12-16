# MSD-X008-NanoKVM_IO_Shield
NanoKVM LiteとATXマザーのPINを接続するためのボード

## 回路図 / Schematic

![Schematic](./images/SCH_NanoKVM-IO-Shield_Schematic.png)

## 基板 / PCB


| TOP | BOTTOM |
| :---: | :---: |
| ![TOP](./images/2D_PCB_TOP_1.png) | ![BOTTOM](./images/2D_PCB_BOTTOM_1.png) |
| ![TOP](./images/2D_PCB_TOP_2.png) | ![BOTTOM](./images/2D_PCB_BOTTOM_2.png) |

## 3Dビュー / 3D View

| | |
| :---: | :---: |
| ![3D-3](./images/3D_PCB_NanoKVM-IO-Shield_3.png) | ![3D-2](./images/3D_PCB_NanoKVM-IO-Shield_2.png) |

## パーツリスト / Parts List

| No. | Quantity | Comment | Part Number | Manufacturer | Designator |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 電解コンデンサ (33uF, 50V, Φ5x11mm, スルーホール) |  | | C-B1 |
| 2 | 1 | コンデンサ (33uF, スルーホール) |  |  | C-B2 |
| 3 | 4 | チップLED (1005/0402サイズ) | | | LED1,LED2,LED3,LED4 |
| 4 | 1 | ピンヘッダ / ピンソケット (2.54mmピッチ, 2x6極) |  | | P1 |
| 5 | 2 | チップ抵抗 (330Ω, 3216/1206サイズ) | CRCW1206330RJNEAC | Vishay Dale | R1,R2 |
| 6 | 1 | チップ抵抗 (330Ω, 1608/0603サイズ) |  | | R3 |
| 7 | 3 | フォトリレー / フォトMOSリレー (4ピン SOP) | TLP172GM(TPL,E | TOSHIBA | U1,U2,U3 |
| 8 | 1 | OLEDディスプレイモジュール (1.3インチ, 128x64) | 1.3寸OLED显示屏12864 | | U5 |
| 9 | 1 | 三端子レギュレータ (5V入力, 3.3V出力, TO-220) | TA48033S | HXY MOSFET | U-B1 |
| 10 | 1 | USB Type-A コネクタ (スルーホール) | USB-A | | USB-B1 |
| 11 | 1 | KVMモジュール | NanoKVM Lite | Sipeed | X1 |



NanoKVM Lite OS
https://github.com/sipeed/NanoKVM/releases#release-v1.4.3


## 3D モデル / 3D Model

| | |
| :---: | :---: |
| ![3D-3](./images/3DModel_1.png) | ![3D-2](./images/3DModel_2.png) |


## 組み立て後 / Assembled

| | | | |
| :---: | :---: | :---: | :---: |
| ![Assembled-001](./images/NanoKVMLite-V2_0_Assembled-001.png) | ![Assembled-002](./images/NanoKVMLite-V2_0_Assembled-002.png) | ![Assembled-003](./images/NanoKVMLite-V2_0_Assembled-003.png) | ![Assembled-004](./images/NanoKVMLite-V2_0_Assembled-004.png) |


## OLED の再認識 / OLED Re-Detect

OLEDの認識は以下を実行することで認識してくれます。

```/kvmapp/system/init.d/S15kvmhwd -re-detect```


|  |
| :---: |
| ![ReDetect-001](./images/NanoKVMLite-V2_0-ReDetect-001.png) |




## ライセンス / License

**No License**

本リポジトリは公開していますが、ライセンスは付与していません。  
参照・閲覧は自由ですが、利用（複製・改変・再配布等）はご遠慮ください。


## 注意事項

本プロジェクトの回路設計は素人によるものです。  
設計の正確性や安全性は保証できませんので、あらかじめご了承ください。
