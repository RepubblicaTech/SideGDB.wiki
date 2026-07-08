> [!WARNING]
> This guide is for SideGDB `v0.3.0-alpha.2` and upwards. If you have downloaded `v0.3.0-alpha.1` or `v0.2.x`, read [this guide](https://github.com/RepubblicaTech/SideGDB/wiki/Setting-up-the-repository-(for-v0.3.0%E2%80%90alpha.1-or-v0.2.x)).

# Downloading the icons
Make sure to download [Fugue Icons](https://p.yusukekamiyamane.com/) and [fugue-2x](https://github.com/chrisjbillington/fugue-2x-icons). Download the ZIP archives and, if you want, extract them somewhere.

# Setting up the directories
Create the `fugue` directory inside `assets` in your downloaded copy of the SideGDB source.

# Copying files
From the original Fugue Icons folder, copy icons and icons-shadowless from the root of the pack to assets/fugue in the repository. Plus, from inside the bonus folder in the pack, copy the folowing folders also to `assets/fugue`:

```
animated
icons-24
icons-32
icons-shadowless-24
icons-shadowless-32
```

From the `fugue-2x` pack, copy **the contents** of `icons-2x` and `icons-shadowless-2x` into their respective `icons-32` folders
```
icons-2x/* -> icons-32
icons-shadowless-2x/* -> icons-shadowless-32
```
## Final structure
Below is the expected directory structure inside `assets`:

<img width="300" alt="fugue_setup" src="https://github.com/RepubblicaTech/SideGDB/blob/dev/repo_assets/fugue_setup.png?raw=true" />

> [!NOTE]
> Don't mind the README.txt and FILENAME.txt. You don't have to copy them.

# Installing dependencies

> [!TIP]
> It's highly recommened to [create a virtual environment](https://docs.python.org/3/library/venv.html#creating-virtual-environments) to install the dependencies.

If you can use pip on your system, then `pip install -r requirements.txt` should be enough.
If you're running a Linux distro, below is a table for the packages to install for the main derivatives:

| Python package | Debian (`apt`) | Arch Linux (`pacman`/AUR) | Fedora (`dnf/yum`) (most likely `dnf`) |
|-------|--------|----------|-----------|
| [PySide6](https://pypi.org/project/PySide6/) | `python3-pyside6.qtcore`<br>`python3-pyside6.qtgui`<br>`python3-pyside6.qtwidgets`<br>or<br> `python3-pyside6.{qtcore,qtgui,qtwidgets}` | [`pyside6`](https://archlinux.org/packages/extra/x86_64/pyside6/) | [`python3-pyside6`](https://packages.fedoraproject.org/pkgs/python-pyside6/python3-pyside6/) |
| [pygdbmi](https://pypi.org/project/pygdbmi/) | N/A (install with `pip install --break-system-packages`) | [`python-pygdbmi`](https://archlinux.org/packages/extra/any/python-pygdbmi/) | [`python3-pygdbmi`](https://packages.fedoraproject.org/pkgs/python-pygdbmi/python3-pygdbmi/)
| [loguru](https://pypi.org/project/loguru/) | [`python3-loguru`](https://packages.debian.org/it/trixie/python3-loguru) | [`python-loguru`](https://archlinux.org/packages/extra/any/python-loguru/) | [`python3-loguru`](https://packages.fedoraproject.org/pkgs/python-loguru/python3-loguru/)

# Compile the QResource file

For the assets to be found and used in SideGDB, you must compile `assets/assets.qrc` so that the needed resources can be imported and used.
Make sure to have `pyside6-tools` installed (It should already be installed with the pip package, and the package should be called the same if you want to search it on your distro's package manager).
Run:
```bash
pyside6-rcc assets/assets.qrc -o src/assets_helpers/assets.py
```
and you should be good to go :)

# Done! :D

Now you can run SideGDB with:
```
python3 src/main.py
```

If you want to package SideGDB as an application, check out [this guide](https://github.com/RepubblicaTech/SideGDB/wiki/Packaging-SideGDB-as-an-application).