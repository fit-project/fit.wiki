This is a brief guide to explain our steps to make a binary file from fit.py. For more information about pyinstaller go [here](https://pyinstaller.org/en/stable/)

## **Prerequisites**
Make sure you have installed **FIT** on your development machine as explained in the fit [repository](https://github.com/fit-project/fit/)

## Windows
Below you find are the steps taken to create an executable on windows 11 whit [Git Bash](https://gitforwindows.org/).

* **First you need to install pyinstaller in your poetry virtualenvs. To do this, just to type the command** `poetry add pyinstaller`.
Currently (_version 5.8.0_)  it's possible after the command you receive the following error. To resolve it just replace the python property in the _pyproject.toml_ file from `python = "^3.9"` to `python = ">=3.9,<3.12"`.

![image](https://user-images.githubusercontent.com/1495067/221174286-bfa63598-a50d-44dd-b697-aab10b65c8ec.png)

* **From command promt type:**
```
pyinstaller --distpath=./pyinstaller/windows/dist --workpath=./pyinstaller/windows/build ./pyinstaller/windows/fit-console.spec
```
**or**
```
pyinstaller --distpath=./pyinstaller/windows/dist --workpath=./pyinstaller/windows/build ./pyinstaller/windows/fit-no-console.spec
```

* **Copy asset and whois directories in the dist dir:**
```
cp -r asset/ pyinstaller/windows/dist/asset
cp -r whois/ pyinstaller/windows/dist/whois
```
* **Go to dist dir and launch fit:**
```
cd pyinstaller/windows/dist/; ./fit.exe
```

* **If you don't use _spec_ file:**
```
pyinstaller --noconfirm --onefile --console --clean --add-data ./whois/data;./whois/data --additional-hooks-dir=./pyinstaller/windows/hooks --icon=../icon.png --specpath=./pyinstaller/windows/ --distpath=./pyinstaller/windows/dist --workpath=./pyinstaller/windows/build fit.py
```
**or**
```
pyinstaller --noconfirm --onefile --windowed --clean --add-data ./whois/data;./whois/data --additional-hooks-dir=./pyinstaller/windows/hooks --icon=../icon.png --specpath=./pyinstaller/windows/  --distpath=./pyinstaller/windows/dist --workpath=./pyinstaller/windows/build fit.py
```


