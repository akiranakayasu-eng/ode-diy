# ODE-DIY — 自作の Art-Net / sACN → DMX512 ノード

日本語 | [English](#english)

Art-Net と sACN（E1.31）を LAN で受けて DMX512 を出す、手作りの照明用ノード（「箱」）。照明操作ソフト miseru の画面を本体に内蔵し、ブラウザから WebSocket で照明を動かせる。

A DIY Art-Net / sACN to DMX512 node with a built-in web UI (miseru) over HTTP/WebSocket.

## 版

| 版 | マイコン | 状態 | 場所 |
|---|---|---|---|
| rev A | STM32F407VGT6 + LAN8742A（有線 LAN） | 基板を作って手実装 1 台が動いている。実機に書き込んで動いているのはファーム v0.3.0。このリポジトリのファームは v0.3.6（v0.3.1 以降は試験版（Linux）でだけ確認） | [hardware/revA](hardware/revA/) |
| rev B | ESP32-S3-WROOM-1-N16R8 + W5500（Wi-Fi と有線の併用） | **作業中**。本体の回路図と PCB、天板の回路図と PCB まで（どれも未発注で、まだ直している。版はそれぞれの README）。ファームはこれから | [hardware/revB](hardware/revB/) |

## フォルダ

- `hardware/revA/ode_main/` … rev A の KiCad 一式、ガーバー（JLCPCB 用 4 層）、部品リスト、レビューと立ち上げの記録
- `hardware/revA/case/` … ケース板（天板・底板、基板材で作る）
- `hardware/revB/ode_main/`・`ode_top/` … rev B の本体と天板の回路図・PCB、ケースの寸法モデル、構成案、点検記録
- `firmware/` … ファーム。機種に依らない部分（`app/`）と機種ごとの部分（`port/stm32/`、Linux で試す `port/host/`）に分かれている。rev B は `port/esp32/` を足す予定。ビルド・書き込み・試し方は [firmware/README.md](firmware/README.md)
- `docs/websocket-spec.md` … miseru と箱のあいだの WebSocket とロックの仕様
- `tools/` … 試験用の小さな道具（sACN の送信など）

## できること（rev A、ファーム v0.3.6）

- Art-Net 4（ArtPoll / ArtDmx）と sACN を受けて DMX 1 ユニバースを出す
- 本体に miseru の画面を内蔵（差し替え可）。WebSocket で操作し、送り手を 1 つにロックする
- `/setup` で PIN の変更と画面の差し替え（LOCK ボタン SW2 を 3 秒押してから 10 分の間だけ）。SW2 を 10 秒押すと USB DFU のファーム更新モード（**実機では未確認**）
- 初期値: IP 192.168.1.223、マスク 255.255.255.0、PIN 1234（本体ボタンで初期化）。家の LAN が 192.168.1.x のときは、PC と直結するか番号が重ならないか確かめる

## 基板の図

![rev A の基板（上面の 3D 表示）](docs/img/ode-diy_revA_pcb.jpg)

## ライセンス

- 基板・ケース（`hardware/`）: [CERN-OHL-P-2.0](LICENSE-HARDWARE)。著作者表示は [hardware/NOTICE](hardware/NOTICE)
- 仕様の文書（`docs/websocket-spec.md`）: [MIT](LICENSE-FIRMWARE)。基板の図（`docs/img/`）: [CERN-OHL-P-2.0](LICENSE-HARDWARE)（著作者表示は [hardware/NOTICE](hardware/NOTICE)）
- ファーム・道具・スクリプト（`firmware/`、`tools/`、`hardware/` の中の `*.py`・`*.sh`）: [MIT](LICENSE-FIRMWARE)
- 同梱の外部のもの（それぞれのライセンスに従う）
  - lwIP（BSD-3-Clause、`firmware/vendor/lwip/COPYING`）
  - CMSIS と STM32F4 のデバイスファイル（Apache-2.0、`firmware/vendor/cmsis/LICENSE.txt`・`firmware/vendor/cmsis_f4/LICENSE.md`）。`firmware/port/stm32/startup_stm32f407xx.s` と `system_stm32f4xx.c` も STMicroelectronics 製で Apache-2.0
  - `firmware/app/assets_gen.c` は miseru のビルド済みの画面（ライセンスは公開版 miseru の LICENSE を参照）で、React（MIT）などを含む
  - KiCad 標準ライブラリの記号と足の形（CC-BY-SA 4.0、設計への利用は例外で自由）
- ENTTEC・ODE は ENTTEC 社の商標。このプロジェクトは ENTTEC 社と関係がない

## 注意

個人の手作りの記録です。動作は保証しません。商用の DMX 機器と同じ安全基準での試験はしていません。

---

## English

**ODE-DIY: a DIY Art-Net / sACN to DMX512 node.** A hand-made lighting node (the "box") that receives Art-Net and sACN (E1.31) on a LAN and outputs DMX512. It embeds the screen of the lighting app miseru, so lights can be operated from a browser over WebSocket.

### Revisions

| Rev | MCU | Status | Location |
|---|---|---|---|
| rev A | STM32F407VGT6 + LAN8742A (wired LAN) | A board was made and one hand-assembled unit works. The firmware running on the real unit is v0.3.0; the firmware in this repository is v0.3.6 (v0.3.1 and later are verified only on the test build for Linux) | [hardware/revA](hardware/revA/) |
| rev B | ESP32-S3-WROOM-1-N16R8 + W5500 (Wi-Fi and wired together) | **Work in progress.** Schematic and PCB of the main board and the top board (none ordered yet, still being revised; versions are in each README). Firmware to come | [hardware/revB](hardware/revB/) |

### Folders

- `hardware/revA/ode_main/`: rev A KiCad project, Gerbers (JLCPCB 4-layer), parts list, review and bring-up records
- `hardware/revA/case/`: case plates (top and bottom, made from board material)
- `hardware/revB/ode_main/`, `ode_top/`: rev B main and top board schematics and PCBs, case dimension model, concept, inspection records
- `firmware/`: firmware, split into the device-independent part (`app/`) and per-device parts (`port/stm32/`, and `port/host/` for trying on Linux). rev B will add `port/esp32/`. Build, flash and test instructions: [firmware/README.md](firmware/README.md)
- `docs/websocket-spec.md`: WebSocket and lock specification between miseru and the box (Japanese)
- `tools/`: small test tools (e.g. sending sACN)

### What it does (rev A, firmware v0.3.6)

- Receives Art-Net 4 (ArtPoll / ArtDmx) and sACN and outputs one DMX universe
- Embeds the miseru UI (replaceable). Operated over WebSocket, with a single sender locked in
- `/setup` changes the PIN and replaces the UI (only for 10 minutes after holding the LOCK button SW2 for 3 s). Holding SW2 for 10 s enters USB DFU firmware-update mode (**not verified on real hardware**)
- Defaults: IP 192.168.1.223, mask 255.255.255.0, PIN 1234 (reset with the on-board button). If your home LAN is 192.168.1.x, connect directly to the PC or make sure the addresses do not collide

### Board picture

See the rev A PCB 3D view above (`docs/img/ode-diy_revA_pcb.jpg`).

### License

- Boards and case (`hardware/`): [CERN-OHL-P-2.0](LICENSE-HARDWARE). Attribution: [hardware/NOTICE](hardware/NOTICE)
- Specification document (`docs/websocket-spec.md`): [MIT](LICENSE-FIRMWARE). Board pictures (`docs/img/`): [CERN-OHL-P-2.0](LICENSE-HARDWARE) (attribution in [hardware/NOTICE](hardware/NOTICE))
- Firmware, tools and scripts (`firmware/`, `tools/`, `*.py` and `*.sh` in `hardware/`): [MIT](LICENSE-FIRMWARE)
- Bundled third-party items (under their own licenses): lwIP (BSD-3-Clause, `firmware/vendor/lwip/COPYING`); CMSIS and STM32F4 device files (Apache-2.0, `firmware/vendor/cmsis/LICENSE.txt`, `firmware/vendor/cmsis_f4/LICENSE.md`; `firmware/port/stm32/startup_stm32f407xx.s` and `system_stm32f4xx.c` are also STMicroelectronics, Apache-2.0); `firmware/app/assets_gen.c` is miseru's built UI (see the public miseru LICENSE) and includes React (MIT) etc.; KiCad standard library symbols and footprints (CC-BY-SA 4.0, with a design-use exception)
- ENTTEC and ODE are trademarks of ENTTEC. This project is not affiliated with ENTTEC

### Notice

This is a personal, hand-made record. No warranty of operation. It has not been tested to the safety standards of commercial DMX equipment.
