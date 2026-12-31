---
type: source
summary: GRINEdit alpha0.10 のソース配布。SourceForge grinedit/alpha-0.10 の alpha0.10-src.zip
sources:
  - alpha0.10-src.zip
---

# alpha0.10-src（GRINEdit alpha0.10 ソース）

[GRINEdit](../entities/GRINEdit.md) alpha0.10 のソース配布物。SourceForge `grinedit/alpha-0.10` の `alpha0.10-src.zip` を `alpha0.10-src/` に展開したもの。

## 内容
- Java ソース **63 ファイル**
- Python/[Jython](../concepts/jython.md) スクリプト **35 ファイル**（`pythonScripts/`。`initMenu.py`, `initMouseMediator.py`, `legacyLoader.py` 等）
- CVS metadata（`:ext:hiroka-n@cvs.sourceforge.jp:/cvsroot/rel-visualizer` を指す）
- `pythonScripts/sample` 以下にバンドルされた生成済み/ランタイム成果物
- メインクラス: `org.nishiohirokazu.grinEdit.GraphVisualizerTest`

## 注意点 / 欠落
- ソース zip には **`config.py` が含まれていなかった**。このマシン用にローカルの `alpha0.10-src/config.py` を別途追加した。当時の `config.py` は[バイナリ配布](GRINEdit-alpha0.10-bin.md)の zip に入っており、追加したものとは内容が違う（`JYTHON_PATH` など）。
- `alpha0.10-src/` は zip の中身そのままではない。`config.py` の追加のほかに、デモ用データを起動時に読み込むための変更が 2 ファイルに入っている: `GraphVisualizerTest.java`（system property `grinedit.demo.legacy` を Jython へ渡す）と `pythonScripts/start.py`（渡されたファイルを `legacyLoader` で読む）。**2006年当時のコードを確かめるときは `alpha0.10-src.zip` を見る**（`llm-wiki.md` 末尾の source reading notes の「Demo helper added」、および zip との比較より）。
- 2006年当時のソースツリーは日本語コメント等で**エンコーディングが混在**している。コンパイルは `javac -encoding ISO-8859-1` で通る（[macOS復元手順](../analyses/macos-restoration-alpha0.10.md)参照）。

## 関連
- バイナリ配布: [GRINEdit-alpha0.10-bin](GRINEdit-alpha0.10-bin.md)
- 復元手順とハマりどころ: [macOS復元手順](../analyses/macos-restoration-alpha0.10.md)

## Updates

- 2026-12-31: `alpha0.10-src.zip` と `alpha0.10-src/` を全ファイル比較し、違いが `config.py` の追加と、`GraphVisualizerTest.java`・`pythonScripts/start.py` の変更の 3 件だけであることを「注意点」に書いた。それまでは `config.py` の追加しか書いていなかった。
