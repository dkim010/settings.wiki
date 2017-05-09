* mac
  * brew install pyenv
  * brew install pyenv-virtualenv
  * brew upgrade bash
    * bash upgrade를 안하면 bash가 안켜지는 불상사가 발생할 수 있음...
* linux
  * https://github.com/dkim010/settings/blob/master/scripts/pyenv_local_install.sh
    * python version 2.7.13, 3.6.1
* inti env in profile
```bash
export PATH="$HOME/.pyenv/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
```
* generate env
  * `pyenv virtualenv $VERSION $NAME`
* set env
  * `pyenv local $NAME`