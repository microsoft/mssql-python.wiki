# Pre-Requisites

## Windows

### Install Python
Minimum supported version required for Python is version 3.10. 

* Download the latest version of Python 3 from the [official Python website](https://www.python.org/downloads/).

Important: Check the options as seen below and click on Install Now

![image](https://github.com/user-attachments/assets/911d7362-3e7d-4361-9521-f9de54bbbc14)

Post installation, Disable path length limit and then close.

* Verify the installation by running `python --version` on command prompt. It should show the current version.

***
_**Common Troubleshooting**_

* If Windows Store opens up the Python 3.13 page, then click on Get button.
* If you encounter the `python is not recognized` error, please refer to online resources for instructions on how to manually add Python to your PATH.
***

## MacOS

### Install Python3 if it’s not already available (macOS usually ships with Python 2 by default).
```bash
brew install python
```
or
```bash
brew upgrade python
```
#### Verify
```bash
python3 --version
```
***

## Linux

We support **Ubuntu**, **Debian**, and **RHEL / CentOS** distributions.
### Install Python 3.10+

#### On Ubuntu / Debian
```bash
sudo apt update
sudo apt install python3 python3-venv python3-pip
```

#### On RHEL / CentOS
```bash
sudo yum install python3 python3-venv python3-pip
```

#### On newer Fedora / RHEL systems
```bash
sudo dnf install python3 python3-venv python3-pip
```

#### Verify
```bash
python3 --version
```
***
# Package Installation Steps

## Install using pip
_Steps (1) and (2) are optional for Windows and can be skipped._

### 1. Create a virtual environment
Open a terminal (cmd / PowerShell on Windows, Terminal on Mac/Linux), switch to your working directory and run: (replace python3 with python in case of error): 
```python
python3 -m venv myvenv
```
### 2. Activate the virtual environment:
| OS          | Command                     |
|-------------|-----------------------------|
| **Windows** | `myvenv\Scripts\activate`   |
| **Mac/Linux** | `source myvenv/bin/activate` |

This should show a prefix (myvenv) in the command prompt.

### 3. Install mssql-python using pip install
**On Windows/Linux**
```python
pip install mssql-python
```
**On MacOS**
```python
brew install openssl
pip install mssql-python
```




