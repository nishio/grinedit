---
type: analysis
summary: GRINEdit alpha0.10 を Apple Silicon macOS でソースから起動させた復元手順とハマりどころ
sources:
  - alpha0.10-src.zip
  - GRINEdit-alpha0.10.zip
---

# macOS (Apple Silicon) での alpha0.10 ソース復元

2026年に [GRINEdit](../entities/GRINEdit.md) alpha0.10（2006年頃のソース）を Apple Silicon macOS 上でソースからビルド・起動させた際の手順とハマりどころ。

## classpath 戦略
[バイナリ fat jar](../sources/GRINEdit-alpha0.10-bin.md) には Windows 用 SWT が同梱されているため、macOS ではそのままでは GUI が動かない。そこで:

1. ソースを自前でコンパイルしたクラス（`build/classes`）を classpath の**先頭**に置く
2. fat jar は **SWT 以外の依存**（Jython / JFace / XML-RPC / Eclipse runtime）の供給元として使う
3. SWT は macOS Apple Silicon 用の jar を別途用意する

## SWT のバージョン選定（JDK 制約）
- 採用: `org.eclipse.swt.cocoa.macosx.aarch64:3.128.0`（`lib/` に配置）
- Maven Central 最新の `3.134.0` は **Java 21 バイトコード**を要求するが、このマシンの JDK は **19**。そのため最新は使えず 3.128.0 を選定した。

## コンパイル時のエンコーディング
- `javac -encoding ISO-8859-1` でコンパイルする。
- 2006年のソースツリーは日本語コメント等でエンコーディングが混在しており、UTF-8 指定だと失敗する。ISO-8859-1 にすると（バイト列をそのまま通すため）コンパイルが通る。

## 欠落ファイル
- ソース zip に `config.py` が含まれていなかったため、このマシン用に `alpha0.10-src/config.py` を手で追加した。

## 再現スクリプト
- `scripts/build-alpha010.sh` — ソースを `build/classes` にコンパイル
- `scripts/run-alpha010.sh` — `-XstartOnFirstThread` 付きでアプリを起動（macOS の SWT/Cocoa は main スレッド要求のため必須）
- `scripts/run-alpha010-demo.sh` — 同じ起動で、`sampleData/legacy/petersen_colored.txt`（引数で変更可）を読み込ませる

## 動作確認（2026-06-09 JST）
`scripts/run-alpha010.sh` を実行し:
- 5秒間プロセスが生存
- `initMouseMediator.py` と `initMenu.py` のロードをログ出力
- macOS の input method 初期化を例外なく完了

確認後、テストプロセスは意図的に kill した。→ **ソースからの起動は成功**。

ただし、確認できたのは起動までで、グラフの描画は確認できていない。目視では、ウィンドウは開いたが中身は空だった。`pythonScripts/start.py` は既定で `DO_TEST`・`SHOW_DEMO` がともに `False` でデータを読み込まないため、ソース上は空の画面が既定の挙動である。デモ用スクリプトは `petersen_colored.txt` が `legacyLoader` に届いたことをログで確かめたところまでで、描画の目視は残っている（`llm-wiki.md` 末尾の restoration notes / source reading notes より）。

## Open Questions
- JDK を 21 以上に上げれば SWT 3.134.0 を使えるかは未検証。2026-06-10 に Java/SWT 版の延命を中止した方針の下で、追加検証の必要があるか（[rev194 比較と将来判断](rev194-comparison-and-future.md)の Updates より）
- GUI を実際に操作した時の機能完全性（alpha0.10 は起動確認のみで、グラフの描画も未確認。2026-06-10 に Java/SWT 版の延命を中止し、ソースからの仕様抽出へ進めた。操作による機能完全性は未検証）
- alpha0.10 と最新候補 rev194 の機能差分のうち、GUI 操作での挙動の差は未確認。ソース上の主な差分は[rev194 比較と将来判断](rev194-comparison-and-future.md)に記録され、rev194 の現代 macOS 起動確認は 2026-06-10 に中止している

## Updates

- 2026-11-07: 旧項目「JDK を 21 以上に上げれば SWT 3.134.0 を使えるか、その必要があるか」。JDK 21 以上と SWT 3.134.0 の組み合わせを検証した後続記録は確認できないが、Java/SWT 版の延命中止により追加検証の前提が変わったため Open Questions を更新した（commit `a073edb`、`wiki/log.md:59-61`、[rev194 比較と将来判断](rev194-comparison-and-future.md)の Updates 2026-06-10 より）。
- 2026-11-07: 旧項目「GUI を実際に操作した時の機能完全性（起動確認のみで操作確認は未実施）」。GUI の機能完全性は未検証のまま残し、Java/SWT 版の延命を中止してソースから仕様抽出へ進めた状況を追記した。起動確認を操作確認とは扱わない（commit `a073edb`、`wiki/log.md:59-61`、[rev194 比較と将来判断](rev194-comparison-and-future.md)の Updates 2026-06-10 より）。
- 2026-11-07: 旧項目「同梱バイナリ（最新リリース）との機能差分」。バイナリとの機能差分は、ソース上の差分と GUI 操作による確認を分けて残した。rev194 の復元コードが追加され、後続の source 調査で unpin に相当する実装と menu 登録の違いも記録されたが、現代 macOS での rev194 起動確認は中止されている（commit `78aabde`、`a073edb`、`a180c84`、`wiki/log.md:46-53,59-61,135-140`、[rev194 比較と将来判断](rev194-comparison-and-future.md)の Updates より）。
- 2026-12-31: 起動時の画面が空だったこと、それが既定の挙動であること、デモ用スクリプトの存在を足した。`llm-wiki.md` 末尾にだけ書かれていて、このページには届いていなかった。
