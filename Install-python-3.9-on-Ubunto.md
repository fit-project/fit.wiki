I did these steps to install python 3.9 on Kali linux Release: 2023.3 installed on Virtualbox 7.0 where a newer python version was already present.

### Check version
```
$ lsb_release -r                                                                                                                                                                                                                     130 ⨯
No LSB modules are available.
Release:        2023.3
```
### Install dependencies
* I installed all these packages because at first builds I had the problems with different dependencies (eg. lzma, sqlite, openssl)
```
$ sudo apt build-dep python3          
$ sudo apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev \
  libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev \
  xz-utils tk-dev libffi-dev liblzma-dev python3-openssl git
```
### Qt plugin "xcb" problem 