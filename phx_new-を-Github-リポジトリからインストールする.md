```bash
$ git clone https://github.com/phoenixframework/phoenix.git
$ cd phoenix/installer
$ mix archive.uninstall phx_new
$ MIX_ENV=prod mix do archive.build, archive.install
```