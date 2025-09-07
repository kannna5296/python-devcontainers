## 色々めも
* condaで入ったパッケージを見る→conda list
  * minicondaでビルドした時もこっち 
* micromambaで入ったパッケージを見る→micromamba list
* pythonで入ったパッケージを見る→pip list

```
# インストール
micromamba install -y -n base {入れたいパッケージ}
```




# Micromamba vs Ubuntu 22.04 Docker Base

Docker コンテナのベースイメージとして **Micromamba** と **Ubuntu 22.04** を使った場合の違い

---

## 1. ベースイメージの比較

| 項目 | Ubuntu 22.04 | mambaorg/micromamba |
|------|---------------|------------------|
| ベース | フル OS (Debian 系) | 最小限の Linux + Micromamba |
| Python / Conda | デフォルトではなし | Python 最小限 + Conda 互換パッケージ管理 |
| イメージサイズ | 数百 MB〜1GB 以上 | 数十 MB〜100MB 程度 |
| 目的 | OS を自由にカスタマイズ | Python / データ分析環境を軽量・高速に構築 |
| パッケージ管理 | apt / pip (自分でインストール) | micromamba (conda 互換) |

---

## 2. Micromamba の利点

1. **軽量**
   - Python と依存関係だけを最小限で構築可能
2. **依存解決が高速**
   - 複数パッケージの組み合わせも簡単に管理
3. **再現性が高い**
   - YAML で環境定義を固定できる
4. **ビルド高速**
   - C++ 実装で環境構築が速い

---

## 3. Micromamba のデメリット・注意点

1. **最小ベースのため基本ツールが少ない**
   - `git`, `curl`, `vim` などは自分で追加する必要あり
2. **root 作業やユーザー追加で Permission エラーが起きやすい**
   - 例: `useradd` が失敗する
3. **conda コマンドはデフォルトでなし**
   - `micromamba` コマンドで代用する必要がある

---

## 4. 結論

- **Ubuntu ベース**  
  自由度が高いがイメージが大きく、Python 環境の構築に時間がかかる

- **Micromamba ベース**  
  軽量で高速、再現性の高い Python 環境を素早く作れる  
  ただし、基本ツールは自分で追加する必要あり

---

## 5. 参考

- [Micromamba Docker Hub](https://hub.docker.com/r/mambaorg/micromamba)
- [Ubuntu Docker Hub](https://hub.docker.com/_/ubuntu)
