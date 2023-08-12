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
### Download and install Python 3.9
* Once I've installed all the dependencies I downloaded the source of Python 3.9 version
```
$ wget https://www.python.org/ftp/python/3.9.0/Python-3.9.0.tgz
```
* I used below  commands to compile python source code.<br>

```
$ tar xzvf Python-3.9.0.tgz
$ cd Python-3.9.0
$ sudo ./configure --enable-optimizations
$ sudo make altinstall
```
**NB1:** `--enable-optimizations` I found more info about this option [here](https://stackoverflow.com/questions/41405728/what-does-enable-optimizations-do-while-compiling-python)<br>
**NB2:** `make altinstall` is used to prevent replacing the default python binary file /usr/bin/python.

### Cloning repository, create virtualenvs with Poetry and python 3.9
```
$ git clone git@github.com:zitelog/fit.git fit
$ poetry env use $(which python3.9)
```

### Install and run FIT
```
$ poetry install
$ poetry run python fit.py
```
### Qt plugin "xcb" problem 
After When I run this project it shows:

This application failed to start because it could not find or load the Qt platform plugin "xcb".

Available platform plugins are: linuxfb, minimal, offscreen, xcb.

Reinstalling the application may fix this problem. Aborted (core dumped)