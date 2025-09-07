# ベースイメージ
FROM mambaorg/micromamba:2.3.2 

USER root
# 作業ディレクトリ
WORKDIR /workspaces

# vscode ユーザー追加
RUN useradd -ms /bin/bash vscode && chown -R vscode:vscode /workspaces

# vscode ユーザーに切り替え
USER vscode

# PATH に conda を追加
ENV PATH=/opt/conda/bin:$PATH

# 最低限のツールをインストール（Python と git）
# RUN micromamba install -y -n base python git 
# ここでpip list可能になる（python関連のライブラリも入る）
# RUN micromamba install -y -n base boto3 awscli

# キャッシュ削除で軽量化
RUN micromamba clean -a -y
