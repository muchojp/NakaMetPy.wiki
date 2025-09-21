# はじめに
このwikiに``NakaMetPy``の利用方法をまとめます。

## 実行環境
本wikiに記載しているソースを実行するには、``NakaMetPy``のインストールが必要です。
```bash
conda install muchiwo:nakametpy
```
もしくは
```bash
pip install nakametpy
```
  
  
wikiのソースをローカルにダウンロードするには、本GitHubリポジトリをクローンする必要があります。
```bash
git clone https://github.com/muchojp/NakaMetPy.git
```
さらに、このJupyter Notebookを実行するには、pipでライブラリ管理をしている場合、
```bash
pip install notebook ipykernel japanize_matplotlib
```
が必要です。また、Matplotlibのラベルを日本語にするには
```bash
pip install japanize_matplotlib
```
が必要です。必要に応じて各自パッケージをインストールして下さい。


## wikiの構成
wikiは``NakaMetPy``の各パッケージについて記載していきます。2025年1月時点で作成予定のwikiは以下です。
- bufr
- cmaps
- util

需要があれば、他のパッケージについても記載します。


## 各ページリンク
- [aviation](https://github.com/muchojp/NakaMetPy/blob/wiki/wiki/aviation.ipynb)
- [bufr](https://github.com/muchojp/NakaMetPy/blob/wiki/wiki/buft.ipynb)
- [util](https://github.com/muchojp/NakaMetPy/blob/wiki/wiki/util.ipynb)