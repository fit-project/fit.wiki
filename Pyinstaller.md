This is a brief guide to explain our steps to make a binary file from fit.py.

## **Prerequisites**
Make sure you have installed **FIT** on your development machine as explained in the fit [repository](https://github.com/fit-project/fit/)

## Windows
Below you find are the steps taken to create an executable on windows 11.

1. **INSTALL pyinstaller:**
Currently (_version 5.8.0_) if you run the command `poetry add pyinstaller` it's possible that there is the following error. To resolve it just replace the python property in the _pyproject.toml_ file from `python = "^3.9"` to `python = ">=3.9,<3.12"`.

![image](https://user-images.githubusercontent.com/1495067/221174286-bfa63598-a50d-44dd-b697-aab10b65c8ec.png)
