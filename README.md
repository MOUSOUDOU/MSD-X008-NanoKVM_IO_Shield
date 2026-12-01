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

| No. | Quantity | Comment | Designator |
| --- | --- | --- | --- |
| 1 | 1 | 33uF | C-B1 |
| 2 | 1 | 33uF | C-B2 |
| 3 | 1 | 2.54-2*6P_JX | P1 |
| 4 | 2 | 330Ω | R1,R2 |
| 5 | 3 | TLP172GM | U1,U2,U3 |
| 6 | 1 | 0.96インチ OLEDディスプレイモジュール (128x64 / SSD1306) | U5 |
| 7 | 1 | TA48033S | U-B1 |
| 8 | 1 | USB-A | USB-B1 |
| 9 | 1 | NanoKVM Lite | X1,X-B1 |


| No. | Quantity | Comment | Part Number | Manufacturer | Designator |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 電解コンデンサ (33uF, 50V, Φ5x11mm, スルーホール) |  | | C-B1 |
| 2 | 1 | コンデンサ (33uF, スルーホール) | DCH331K22YR N6FK5G8 | | C-B2 |
| 3 | 1 | ピンヘッダ / ピンソケット (2.54mmピッチ, 2x6極) | | | P1 |
| 4 | 2 | チップ抵抗 (330Ω, 3216/1206サイズ) | CRCW1206330RJNEAC | Vishay Dale | R1,R2 |
| 5 | 3 | フォトリレー / フォトMOSリレー (4ピン SOP) | TLP172GM(TPL,E | TOSHIBA | U1,U2,U3 |
| 6 | 1 | OLEDディスプレイモジュール (0.96インチ, 128x64, SSD1306) |  | | U5 |
| 7 | 1 | 三端子レギュレータ (5V入力, 3.3V出力, TO-220) | TA48033S | | U-B1 |
| 8 | 1 | USB Type-A コネクタ (スルーホール) | USB-A | | USB-B1 |
| 9 | 2 | KVMモジュール | NanoKVM Lite | Sipeed | X1,X-B1 |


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
