### zsh

```shell
$ apt-get install zsh
$ chsh -s /bin/zsh
$ curl -L https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh | sh
```

Set theme in .zshrc to "nanotech"

### transparency

```shell
Xcompmgr
$ echo "xcompmgr -c &" >> ~./xprofile

transset
$ echo "[ -n "$XTERM_VERSION" ] && transset -a >/dev/null" >> ~./.zshrc
```

### xterm config

```shell
$ xrdb -merge ~/.Xresources
```