# ベースに Miniconda の公式イメージを使用
FROM continuumio/miniconda3:4.11.0

# 環境変数（後で conda init が効くように）
ENV PATH /opt/conda/bin:$PATH

# ユーザー作成（VS Code Devcontainer 互換）
RUN useradd -ms /bin/bash vscode \
  && chown -R vscode:vscode /opt/conda

USER vscode
WORKDIR /workspaces
