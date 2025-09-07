# 公式Dockerfileを読んでみる

## add_micromamba

https://github.com/mamba-org/micromamba-docker/blob/main/examples/add_micromamba/Dockerfile

すでにあるDockerイメージに後付けてmicromambaだけを淹れたい時

### Devcontainer における Micromamba 利用のメリット

この Devcontainer では、既存の Docker イメージに Micromamba を追加して Python やデータ分析系ライブラリを管理しています。  
ここでは `apt-get` と `micromamba` の違い、メリットをまとめています。

---

### 1. apt-get と Micromamba の違い

| 項目 | apt-get | Micromamba / Conda |
|------|---------|------------------|
| インストール対象 | OS パッケージ（Debian/Ubuntu リポジトリ） | Python/R/ライブラリ/ツールなど言語系パッケージ |
| バージョン管理 | 古いバージョンが多く、固定が難しい | チャンネル指定で最新・任意バージョンを選択可能 |
| 依存関係の解決 | OS パッケージ間の依存のみ | 言語やライブラリ間の依存を自動で解決 |
| 仮想環境対応 | なし | 環境ごとに隔離可能（base / env1 / env2 など） |
| クリーンアップ | `apt-get clean` でキャッシュ削除のみ | `micromamba clean --all` で不要ファイルを一括削除可能 |
| OS 依存性 | 高い | 低い（Linux, Windows, macOS でもほぼ同じ手順で環境再現） |

---

### 2. Micromamba を既存イメージに入れるメリット

1. **ベースイメージはそのまま**  
   - 例: `tomcat:9-jdk17-temurin-focal` に Micromamba を追加するだけで Tomcat や JDK を壊さずに利用可能。

2. **パッケージのバージョンを柔軟に管理**  
   - Python や numpy、pandas などのライブラリを自由に指定してインストール可能。

3. **開発環境と本番環境の整合性**  
   - OS に依存せず同じ環境を再現可能。  
   - CI/CD や Devcontainer 上で「ローカルと同じ環境」を作りやすい。

4. **イメージ軽量化が容易**  
   - 不要なキャッシュや一時ファイルを `micromamba clean --all` で簡単に削除。

---

💡 **まとめ**  
- apt-get は OS パッケージ向け  
- Micromamba はライブラリや言語環境の依存関係解決・バージョン管理向け  
- 「OS はそのままに、Python や分析ライブラリだけ自由に扱いたい」場合に非常に便利


