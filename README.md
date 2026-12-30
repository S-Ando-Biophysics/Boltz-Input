# Boltz用のインプットファイルを作成するサイト

このリポジトリでは、立体構造予測AI「Boltz」のインプットファイルを簡単に作成するためのウェブサイトのソースコードを公開しています。Boltz本体や公式ツールではありません。

ウェブサイトには次のURLからアクセスできます。
https://s-ando-biophysics.github.io/Boltz-Input/

## Boltzの公式サイト

- 公式HP：https://boltz.com/
- 公式GitHub：https://github.com/jwohlwend/boltz

## Boltzのインストール方法

condaで仮想環境を構築してインストールする方法が安全である。

```
conda create -n boltz python pip -y
conda activate boltz
pip install boltz[cuda] -U
```

## Boltzの実行方法

1. [本サイト](https://s-ando-biophysics.github.io/Boltz-Input/)で構造予測したい分子の情報（配列など）を入力し、インプットファイルを作成する。できたファイル（yaml形式）を`構造予測を実行したいディレクトリ`に保存する。

2. コマンドライン上で`構造予測を実行したいディレクトリ`に移動し、そこで以下のコマンド（例）を実行する。ただし、上記のように`conda`でインストールした場合は、実行前に`conda activate boltz`というコマンドを実行する必要がある。

    ```
    boltz predict <name>.yaml \
     --model boltz2 \
     --accelerator gpu \
     --diffusion_samples 5
    ```

3. 結果は `boltz_results_input` → `predictions` → `インプットファイル名と同じ名前のフォルダ` の中に入っている。



