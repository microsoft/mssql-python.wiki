# Pre-Requisites

## Windows

### Install Python
Minimum supported version required for Python is version 3.13. 

* Download the latest version of Python 3 from the [official Python website](https://www.python.org/downloads/).

Important: Check the options as seen below and click on Install Now

![image](https://github.com/user-attachments/assets/911d7362-3e7d-4361-9521-f9de54bbbc14)

Post installation, Disable path length limit and then close.

* Verify the installation by running `python --version` on command prompt. It should show the current version.

***
**Common troubleshooting**

_If Windows Store opens up the Python 3.13 page, then click on Get button._

_If you encounter the_ `python is not recognized` _error, please refer to online resources for instructions on how to manually add Python to your PATH._
***


# Package installation Steps

## Install using pip
_Steps (1) and (2) are optional for Windows and can be skipped._

1. Create a virtual environment Open the command prompt in your folder and run below (replace python3 with python in case of error): 
```python
python3 -m venv myvenv
```
2. Activate the virtual environment For Windows:
```python
myvenv\Scripts\activate
```
This should show a (myvenv) prefix in the command prompt.

3. Set Connection String as ENV variable (replace with your server details) 
_The following example demonstrates connection string for Azure SQL Database._
```python
set DB_CONNECTION_STRING=SERVER=tcp:sample.database.windows.net,1433;DATABASE=<your_databasename>;UID=<your_userid>;PWD=<your_password>;Encrypt=yes;
```
**Using EntraID Authentication**

In the server string, use ```Authentication=ActiveDirectoryPassword;``` to use EntraID UID and Password (applicable for all platforms).

For Windows only, use ```Authentication=ActiveDirectoryInteractive;``` to use interactive MFA.

4. Run pip install to install the package in your environment
```python
pip install mssql-python --upgrade
```
_Use --upgrade to keep it updated to the latest version._

5. Run the main\sample scripts for test
```python
python main.py
```








