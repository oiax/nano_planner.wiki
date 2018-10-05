## Ubuntu 18.04 のセットアップ

* GCP に 1CPU, 2GB Mem. の VM インスタンスを作成。
* https://packages.erlang-solutions.com/erlang/ を見て、Erlang 21.1 と Elixir 1.7.3 をインストール。
* 専用のユーザー `kuroda` を作成。※本当は、`exapp` ユーザーを作れば良かったと思う。

## ソースコードの変更

* DigitalOcean の解説記事 [Step 5](https://www.digitalocean.com/community/tutorials/how-to-automate-elixir-phoenix-deployment-with-distillery-and-edeliver-on-ubuntu-16-04#step-5-%E2%80%94-configuring-the-project-to-use-distillery-and-edeliver) を参照して、セットアップ。

## ビルド＆デプロイ

```
$ mix edeliver build release --branch=foobar
$ mix edeliver deploy release to production
```

