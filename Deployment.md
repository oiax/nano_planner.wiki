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
$ mix edeliver build release --branch=foobar
$ mix edeliver deploy release to production --branch=foobar
$ mix edeliver migrate production
```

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
$ mix edeliever start production
fatal: ambiguous argument 'master': unknown revision or path not in the working tree.
Use '--' to separate paths from revisions, like this:
'git <command> [<revision>...] -- [<file>...]'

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

上記のエラーは、サーバーのポート4000を空けることにより解消される。

```
fatal: ambiguous argument 'master': unknown revision or path not in the working tree.
Use '--' to separate paths from revisions, like this:
'git <command> [<revision>...] -- [<file>...]'

EDELIVER NANO_PLANNER WITH START COMMAND

-----> starting production servers

production node:

  user    : kuroda
  host    : nanoplanner.oiax.jp
  path    : /home/kuroda/app_release
  response: already running
```