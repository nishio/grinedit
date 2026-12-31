---
type: analysis
summary: TODO の未完了項目に対する rev194 比較、逆復元可能性、Java/WASM/GitHub 公開判断
sources:
  - alpha0.10-src.zip
  - GRINEdit-alpha0.10.zip
  - grinedit-bin-rev194-20070115173728.zip
  - rev194-recovered-src/
  - raw/init.md
---

# rev194 比較と将来判断

2026-06-09 に `TODO.md` の未完了項目を調査した結果。主な比較対象は [alpha0.10 ソース](../sources/alpha0.10-src.md)、[alpha0.10 バイナリ](../sources/GRINEdit-alpha0.10-bin.md)、[rev194 バイナリ](../sources/grinedit-bin-rev194.md)。

## 結論

公開ミラー上で確認した最新候補は `grinedit-bin-rev194-20070115173728.zip`。JAIST ミラーでは 2006-06-10 の alpha0.10、2006-11-28 の rev187、2007-01-15 の rev194 が確認でき、rev194 が最も新しい（[rev194 バイナリ](../sources/grinedit-bin-rev194.md)より）。

alpha0.10 と rev194 は、単なる小修正ではなく設計がかなり変わっている。rev194 では `Main-Class` が `GraphVisualizerTest` から `GRINEdit` へ変わり、fat jar から app jar + dependency jar へ移行し、plugin ディレクトリ、YAML/Pickle、JyConsole、CommonGateway が追加され、物理法則クラス群が `PL_*` として拡張されている（[alpha0.10 バイナリ](../sources/GRINEdit-alpha0.10-bin.md)、[rev194 バイナリ](../sources/grinedit-bin-rev194.md)より）。

バイナリからの逆復元は可能性が高い。rev194 の app jar には `.svn/text-base/*.java.svn-base` が 92 ファイル残っており、Java class 93 件の大半はソース断片から直接読める。追加で decompile が必要なのは、`BasicStrokeEdge`, `NewMouseHandler`, `NewMouseMediator` など少数に限られる（[rev194 バイナリ](../sources/grinedit-bin-rev194.md)より）。

現代で Java 版をそのまま発展させる価値は「考古学的復元・仕様抽出」にはあるが、「新規利用されるアプリ」としては低い。SWT/JFace/Jython 2.1/XML-RPC/JYAML/JyConsole など依存が古く、UI 配布も Windows SWT 前提であるため、長期的な価値は JS/Electron または Web/WASM 系への仕様移植で得る方が大きい（[macOS 復元手順](macos-restoration-alpha0.10.md)、[rev194 バイナリ](../sources/grinedit-bin-rev194.md)より）。2026-06-10 時点で、rev194 を現代 macOS 上で起動して挙動観察する試みは中止し、Java/SWT 版の延命は無理と判断した。

## alpha0.10 から rev194 への主な差分

- 配布構造: alpha0.10 は Jython/JFace/XML-RPC/SWT を内包した fat jar。rev194 は `grinedit-app-alpha0.20.jar` と `dependency/*.jar` に分離（[alpha0.10 バイナリ](../sources/GRINEdit-alpha0.10-bin.md)、[rev194 バイナリ](../sources/grinedit-bin-rev194.md)より）。
- 起動クラス: alpha0.10 は `org.nishiohirokazu.grinEdit.GraphVisualizerTest`。rev194 は `org.nishiohirokazu.grinEdit.GRINEdit`（[alpha0.10 ソース](../sources/alpha0.10-src.md)、[rev194 バイナリ](../sources/grinedit-bin-rev194.md)より）。
- 永続化: alpha0.10 には `MA_LoadJSON` / `MA_SaveAsJSON` がある。rev194 では JSON menu action が消え、`MA_SaveAsYaml`、`plugins/grinedit-app/menu-YAML/init.py`、`menu-pickle/init.py`、`sampleData/yaml/` が確認できる。ただし YAML 保存メニューは JYAML のバグに触れたコメントで無効化されており、確認済みの主張は「YAML 読込プラグインと YAML 保存実装が存在」に留める（[alpha0.10 ソース](../sources/alpha0.10-src.md)、[rev194 バイナリ](../sources/grinedit-bin-rev194.md)より）。
- Plugin: rev194 は `PluginClassLoader` により `plugins/` 以下の jar を再帰探索し、`Mediator.loadClass` が通常 classpath で見つからない class を plugin classloader から読む（[rev194 バイナリ](../sources/grinedit-bin-rev194.md)より）。
- GUI/console: rev194 は `GRINEditDefaultGUI` と `JyConsole-1.3.jar` を持ち、`menu-jyconsole` plugin から JyConsole を開く構成（[rev194 バイナリ](../sources/grinedit-bin-rev194.md)、[Jython](../concepts/jython.md)より）。
- レイアウト/物理法則: rev194 は `ILayout`, `SimpleLayout`, `SeparateComponentLayout`, `SparceLayout` を追加し、`config.py` で `DEFAULT_PHYSICAL_LAWS` と `LAYOUT_ENGINE` を指定する。物理法則は alpha0.10 にも `SpringEdge`, `Repulsion`, `Anchor` があり、rev194 では `PL_SpringEdge`, `PL_Repulsion`, `PL_Anchor` になったうえで、`PL_Flow`, `PL_Gravity`, `PL_RigidBody`, `PL_NestedVertex` などが加わった（`alpha0.10-src/` と `rev194-recovered-src/` の `src/org/nishiohirokazu/layout/` の比較、[rev194 バイナリ](../sources/grinedit-bin-rev194.md)より）。
- 外部操作: rev194 は `CommonGateway` に `addVertex`, `addEdge`, `mod*`, `get*`, `batch`, `autoLayout`, `pause`, `rendering` などの共通 API を持ち、XML-RPC/Jython/保存形式の共通入口になっている（[rev194 バイナリ](../sources/grinedit-bin-rev194.md)より）。

## GitHub 公開判断

alpha0.10 ソースを GitHub に出す前提は妥当。著者本人がオーナーで、[GRINEdit](../entities/GRINEdit.md)ページでも権利上の制約はないと整理済み。2026-06-10 に public repo <https://github.com/nishio/grinedit> として公開した。公開対象は、一次資料 zip、展開済み alpha0.10 ソース、復元スクリプト、wiki。`build/`, `lib/`, `raw/`, `alpha0.10-src/cachedir/` は生成物または未整理メモとして公開対象から外した。

rev194 は source zip ではなく binary zip なので、GitHub 公開時は「rev194 のソース」としてではなく、一次資料バイナリとして扱うのが安全。復元ソースを作る場合は別ディレクトリに derivation として明示する。

## Java 版の価値

Java 版は、オリジナル挙動を観察する参照実装として価値がある。特に、rev194 の `CommonGateway`、plugin loader、保存形式、物理法則、レイアウト API は移植時の仕様抽出に使える（[rev194 バイナリ](../sources/grinedit-bin-rev194.md)より）。

一方、現代アプリとして Java/SWT/Jython のまま発展させる価値は限定的。Jython 2.1、SWT/JFace、古い XML-RPC/JYAML/JyConsole への依存が強く、macOS 復元でも SWT の差し替えと `-XstartOnFirstThread` が必要だった（[macOS 復元手順](macos-restoration-alpha0.10.md)、[Jython](../concepts/jython.md)より）。

2026-06-10 の判断として、Java 版は「読むための歴史的実装」に留める。挙動観察がろくにできていない状態で SWT/Jython 依存を現代化するのは費用対効果が悪く、延命はしない。復元ソースから抽出する対象は、データモデル、保存形式、物理法則、操作 API などの仕様に限定する。

## WASM / Web 移植の方向

WASM 移植は「Java bytecode をそのまま WASM に載せる」より、「グラフモデル、物理法則、CommonGateway 相当 API、plugin/保存形式を JS/TypeScript に再実装する」方が現実的。理由は GUI が SWT/AWT 混在であり、Jython スクリプト層も JVM 前提だから（[rev194 バイナリ](../sources/grinedit-bin-rev194.md)、[Jython](../concepts/jython.md)より）。この方針を [TypeScript + Web MVP](typescript-web-mvp.md) として具体化した。

Electron 化または Web アプリ化では、Canvas/WebGL 上に renderer と layout loop を置き、YAML/JSON/Pickle のうち現代で扱いやすい YAML/JSON を移植対象にするのがよい。Pickle は Python/Jython 依存の歴史的互換機能として扱うのが無難。

## 推奨次アクション

1. `rev194-recovered-src/` から、移植に必要な最小仕様を抽出する。
2. 対象を Graph model、Renderable vertex/edge、layout/physical law、YAML/JSON import/export、CommonGateway 相当 API に絞る。
3. Java UI の延命ではなく、TypeScript/Web/Electron 実装に寄せる。

この 3 つは 2026-06-10 に [TypeScript + Web MVP](typescript-web-mvp.md) の仕様と `web/` の初期実装として着手済み（保存形式は YAML のみ実装、JSON は未実装）。現在の残タスクは `TODO.md` の「Next Web」にある。

## Open Questions

- rev194 の source zip または SVN/CVS 履歴はどこかに残っているか
- YAML 保存が JYAML バグにより無効化されている件は、実際の現代 JVM でも再現するか（未検証。2026-06-10 に Java/SWT 版の延命を中止し、TypeScript/Web から仕様移植を進めている）

## Updates

- 2026-06-10: `nishio/grinedit` を public GitHub repository として作成し、初回コミット `0e679e5` を `main` に push。
- 2026-06-10: standalone source zip は見つからなかったが、rev194 バイナリ内の `.svn/text-base` と class decompile から [rev194-recovered-src](../sources/rev194-recovered-src.md)を生成。`scripts/build-rev194-recovered.sh` で Java 19 コンパイル検証済み。
- 2026-06-10: rev194 の現代 macOS 起動確認は中止。Java/SWT 版の延命は無理と判断し、以後は TypeScript/Web/Electron 移植の最小仕様抽出へ進める。
- 2026-06-10: [TypeScript + Web MVP](typescript-web-mvp.md) を作成し、`web/` に初期実装を追加。
- 2026-11-07: 旧項目「WASM と Electron のどちらを最初の移植ターゲットにするか」。最初の移植先は TypeScript/Web、Electron は後段の配布形態と決定済みのため、WASM と Electron の初期ターゲット選択を Open Questions から外した。ブラウザ版 core と Canvas UI の実装も追加されている（commit `e43b677`、`wiki/log.md:63-78`、本ページの Updates 2026-06-10 および [TypeScript + Web MVP](typescript-web-mvp.md)より）。
- 2026-11-07: 旧項目「YAML 保存が JYAML バグにより無効化されている件は、実際の現代 JVM でも再現するか」。現代 JVM での JYAML バグ再現は未検証のまま残し、Java/SWT 版の延命中止と TypeScript/Web 移植への移行を追記した。Web 版は `js-yaml` による入出力を実装している（commit `a073edb`、`e43b677`、`wiki/log.md:59-78`、`web/package.json:11-13`、[TypeScript + Web MVP](typescript-web-mvp.md)より）。
- 2026-12-31: 物理法則クラス群を rev194 での新規追加と書いていたが、`SpringEdge`・`Repulsion`・`Anchor` は alpha0.10 にもあるので直した。「推奨次アクション」に、着手済みであることと現在の残タスクの場所を足した（根拠: 両ソースの `layout/`、`web/src/core/yaml.ts`、`TODO.md`）。
