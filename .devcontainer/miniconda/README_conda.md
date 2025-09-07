# Conda 環境のライブラリ一覧

このdevcontainer環境にインストールされているライブラリとその用途をまとめます。  
（`conda list` の出力をベースに説明を付加）
（miniconda入れただけの環境）

※python関係なく、OSレベルの依存ライブラリも入っている。
pythonでimportできるライブラリが知りたかったらpip listで良い。

---

## 🔧 Conda・環境管理系
- _libgcc_mutex : libgcc の競合回避
- _openmp_mutex : OpenMP の競合回避
- conda : パッケージ・環境管理ツール本体
- conda-content-trust : conda パッケージ署名の検証
- conda-package-handling : conda パッケージ展開処理
- pycosat : 依存解決用 SAT ソルバー
- ruamel_yaml : YAML 読み書き（conda が使用）

## 🔑 セキュリティ・暗号化系
- cryptography : 暗号化・証明書処理
- cffi : C関数呼び出し用の仕組み
- pycparser : Cコード解析（cffi依存）
- pyopenssl : OpenSSL を Python から利用
- openssl : SSL/TLS 実装
- certifi : Python用 CA 証明書リスト
- ca-certificates : OSレベルの CA 証明書

## 🌐 通信系
- requests : HTTPリクエストを送る
- urllib3 : HTTP通信ライブラリ（requests依存）
- charset-normalizer : 文字コード推測
- idna : 国際化ドメイン名(IDN)対応
- pysocks : SOCKSプロキシ通信
- brotlipy : Brotli 圧縮処理

## 🐍 Python 実行環境
- python : Python 3.9 本体
- pip : パッケージ管理ツール
- setuptools : パッケージビルドツール
- wheel : whl 形式パッケージ対応
- six : Python2/3 互換ライブラリ

## 📦 基盤ライブラリ (C系)
- libgcc-ng : GCC ランタイム
- libgomp : OpenMP ランタイム
- libstdcxx-ng : C++ 標準ライブラリ
- ld_impl_linux-aarch64 : ARM64 リンカ
- libffi : 外部関数インターフェース
- zlib : 圧縮ライブラリ (gzip等)
- xz : LZMA 圧縮ライブラリ
- yaml : YAML 処理用ライブラリ
- sqlite : 軽量DB
- ncurses : ターミナル画面制御
- readline : 入力履歴/編集サポート
- tk : GUIツールキット (Tkinter用)
- tzdata : タイムゾーンデータ

## 🧩 ユーティリティ
- tqdm : プログレスバー表示

---

# 📌 実際にコードで使いそうなライブラリ

以下は、開発者が自分で `import` して利用する可能性が高いものです。

- **requests** : APIやWebアクセス  
- **tqdm** : ループ進捗の可視化  
- **sqlite** : 組み込みデータベース  
- **pyopenssl** : SSL証明書操作（必要な場合）  
- **cryptography** : 暗号化処理（必要な場合）  
- **brotlipy** : 圧縮通信（必要な場合）

👉 特によく使うのは **requests** と **tqdm**。  
それ以外は「必要になったら使う」ケースが多いです。
