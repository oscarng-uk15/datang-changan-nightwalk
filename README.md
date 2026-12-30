# 大唐鎮妖司：長安夜行

Web-first 2D grid-based tactical SRPG（Vite + TypeScript + Phaser 3，先 PWA，之後 Capacitor 上架，保留 Electron/Steam seams）。

本 repo 係《大唐鎮妖司：長安夜行》Space（slug: `da-tang-zhen-yao-si-chang-an-ye-xing`）嘅紀錄 repo。

## Development flow

所有 app / Space 改動經 Development Board Ticket 行完整流程：Designer → Developer → Reviewer（APPROVED / CHANGES_REQUESTED）→ Tester（PASS / FAIL）→ Done。

Step 1、2、3 嚴格跟次序做，一張 Ticket 完成先開始下一張，唔並行。

Ticket 入 Done 後自動 batch backup 紀錄去本 repo：一次 commit 全部紀錄檔，開一個文件 PR（唔直接 push main，唔自動 merge）；backup 成功後 Ticket 由 board 移除並保留 archive 紀錄。
