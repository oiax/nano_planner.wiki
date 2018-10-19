## Ubuntu 18.04 のセットアップ

* GCP に 1CPU, 2GB Mem. の VM インスタンスを作成。
* https://packages.erlang-solutions.com/erlang/ を見て、Erlang 21.1 と Elixir 1.7.3 をインストール。
* 他に、`postgres` と `npm` をインストール。
* 専用のユーザー `kuroda` を作成。※本当は、`phoenix` ユーザーを作れば良かったと思う。

## PostgreSQL のセットアップ

* `phoenix` ユーザー（`password 'phoenix'`）を作る。
* `nano_planner_prod` データベース（`owner = phoenix`）を作る。

## ソースコードの変更

* DigitalOcean の解説記事 [Step 5](https://www.digitalocean.com/community/tutorials/how-to-automate-elixir-phoenix-deployment-with-distillery-and-edeliver-on-ubuntu-16-04#step-5-%E2%80%94-configuring-the-project-to-use-distillery-and-edeliver) を参照して、セットアップ。
* https://dev.classmethod.jp/server-side/deploy-elixir-app-by-edeliver/ も参照する。

## ビルド＆デプロイ

```
$ mix edeliver build release --branch=foobar --verbose
$ mix edeliver deploy release to production --branch=foobar --verbose
$ mix edeliver migrate production
```

【注】ビルドサーバー上の `app_config/prod.secret.exs` を書き換えた場合は、ビルドからやり直し。

ビルド時間を短縮。

```
$ mix edeliver build release --branch=foobar --skip-git-clean --skip-mix-clean
```

* `--skip-git-clean` の意味を理解する。
* オートバージョニングを使う場合、`--skip-mix-clean` は使えない。

## シードデータ投入

本番環境でコンソールを開く。

```text
$ cd ~/app_release/nano_planner
$ bin/nano_planner remote_console
> :code.priv_dir(:nano_planner) |> Path.join("repo/seeds.exs") |> Code.require_file()
```

> https://github.com/edeliver/edeliver/issues/116#issuecomment-230093420 を参照。

## 起動

```
$ mix edeliver start production --branch=foobar

EDELIVER NANO_PLANNER WITH START COMMAND

-----> starting production servers

production node:

  user    : kuroda
  host    : nanoplanner.oiax.jp
  path    : /home/kuroda/app_release
  response: ▸  Received 'pang' from nano_planner@127.0.0.1!
▸  Possible reasons for this include:
▸    - The cookie is mismatched between us and the target node
▸    - We cannot establish a remote connection to the node
▸  Received 'pang' from nano_planner@127.0.0.1!
▸  Possible reasons for this include:
▸    - The cookie is mismatched between us and the target node
▸    - We cannot establish a remote connection to the node


START DONE!
```

【注】上記のような出力はエラーの発生を示唆するが、サーバーの開始には成功している。おそらく、`Received 'pang' ...` 云々のメッセージはサーバーの起動時に時間がかかっているために出力されている。

もう一度、同じコマンドを実行した場合は、次のような出力となる。

```
EDELIVER NANO_PLANNER WITH START COMMAND

-----> starting production servers

production node:

  user    : kuroda
  host    : nanoplanner.oiax.jp
  path    : /home/kuroda/app_release
  response: already running
```
