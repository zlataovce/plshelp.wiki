Welcome to the plshelp wiki!

## Installation / Self Hosting
Use the package manager pip to install the required dependencies.

```bash
pip install -r requirements.txt
```
Modify the domain in the config.ini file to your own domain.

```ini
[FLASK]
Domain: https://plshelp.mkdev.ml # Your domain here
```
Make sure you are running Python 3.

```
python ––version
```
Create a .env file that includes:

```
PASTEBIN_API_KEY=apikeyfrompastebin
```