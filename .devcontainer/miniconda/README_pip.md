# Python 環境のライブラリ一覧 (`pip list`)

このdevcontainer環境にインストールされているライブラリとその用途をまとめます。  
（miniconda入れただけの環境）

## 全ライブラリと用途
- brotlipy : Brotli圧縮
- certifi : CA証明書リスト
- cffi : C関数呼び出し用
- charset-normalizer : 文字コード推測
- conda : 環境管理ツール
- conda-content-trust : condaパッケージ署名検証
- conda-package-handling : condaパッケージ展開
- cryptography : 暗号化・証明書処理
- idna : 国際化ドメイン名対応
- pip : パッケージ管理ツール
- pycosat : 依存解決
- pycparser : Cコード解析
- pyOpenSSL : OpenSSL利用
- PySocks : SOCKSプロキシ通信
- requests : HTTPリクエスト
- ruamel-yaml-conda : YAML処理（conda用）
- setuptools : パッケージビルド
- six : Python2/3互換
- tqdm : プログレスバー
- urllib3 : HTTP通信（requests依存）
- wheel : whl形式パッケージ対応

## 実際に使いそうなライブラリ
- requests : APIやWebアクセス  
- tqdm : ループ進捗の可視化  
- pyOpenSSL : SSL証明書操作（必要なとき）  
- cryptography : 暗号化処理（必要なとき）  
- brotlipy : Web通信の圧縮（必要なとき）
