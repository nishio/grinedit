---
type: concept
summary: JVM 上で動く Python 実装。GRINEdit が GUI 挙動のスクリプティングに採用
sources:
  - alpha0.10-src.zip
  - GRINEdit-alpha0.10.zip
  - grinedit-bin-rev194-20070115173728.zip
---

# Jython

JVM 上で動作する Python 実装。[GRINEdit](../entities/GRINEdit.md) は GUI の挙動（メニュー構築・マウス操作のメディエーション等）を Jython スクリプト（`pythonScripts/` の `initMenu.py` / `initMouseMediator.py` 等）で組み立てる設計を採る。

- [ソース版](../sources/alpha0.10-src.md)では `pythonScripts/` に 35 本の Jython/Python スクリプトが同梱される。
- [バイナリ版](../sources/GRINEdit-alpha0.10-bin.md)の fat jar は Jython 本体を内包する。
- この「Java コア + Jython スクリプトで拡張」という構成は、WASM 移植など将来の再実装を検討する際の論点になる（Jython 依存をどう扱うか）。

## Open Questions
- 現在の TypeScript/Web MVP は Jython 実行環境を対象外とし、`CommonGateway` 相当の command layer に置き換える方針。将来 WASM 移植で既存 Jython スクリプト層を扱う場合、Python（Pyodide 等）で再現するか、JS/別言語に書き換えるかは未決（[TypeScript + Web MVP](../analyses/typescript-web-mvp.md)より）

## Updates

- 2026-06-09: [rev194 バイナリ](../sources/grinedit-bin-rev194.md)では `jython-2.1.jar` に加えて `JyConsole-1.3.jar` が依存として分離され、`menu-jyconsole` plugin からコンソールを開く構成が確認できた。
- 2026-11-07: 旧項目「WASM 移植時、Jython スクリプト層を Python（Pyodide 等）で再現するか、JS/別言語に書き換えるか」。現在の移植先は TypeScript/Web で、MVP では Jython を直接移植せず command layer に置き換える方針と `CommandGateway` 実装が追加されているため、Open Questions の前提を更新した。MVP 外の既存スクリプト互換性や将来の WASM 移植での選択は閉じない（commit `e43b677`、`web/src/core/commands.ts:4-28`、`wiki/log.md:63-78`、[TypeScript + Web MVP](../analyses/typescript-web-mvp.md)の方針・Non-goals より）。
