## micromanbaとapt-get使いわけ


* OS と言語環境を分離
* OS パッケージは apt-get で（例、bluetooth。pythonと関係ないやつ）
* Python などの言語ライブラリは Micromamba で
  * env.ymlを使う 


https://github.com/mamba-org/micromamba-docker/blob/main/examples/apt_install/Dockerfile