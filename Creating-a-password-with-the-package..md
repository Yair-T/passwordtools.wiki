# How to create password?
To create password in Python with the 'passwordtools-yt' package, 
We will import the package first: 
```
from passwordtools import PasswordTool
```
After that, to generate the password we will execute the `generate()` command from the `PasswordTool` class:
```
password: str = PasswordTool.generate()
```
And print:
```
print(password)
```