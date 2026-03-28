There are some extra steps to do if you want to run the source code.

- [Installing icon packs](#installing-icon-packs)
  - [Downloading icon packs](#downloading-icon-packs)
  - [Setting up directories](#setting-up-directories)
  - [Final result](#final-result)
- [Installing dependencies](#installing-dependencies)
  - [pip](#pip)
  - [Debian](#debian)
  - [Arch Linux](#arch-linux)
  - [Fedora](#fedora)

# Installing icon packs

## Downloading icon packs

There are two icon packs to be downloaded:

- The original [Fugue Icons](https://p.yusukekamiyamane.com/)
- An [upscaled version of Fugue Icons](https://github.com/chrisjbillington/fugue-2x-icons)

Download the ZIPs and extract them somewhere.

## Setting up directories

In the cloned repository, create the following folders:
```
fugue
fugue-2x
```

From the original Fugue Icons folder, copy `icons` and `icons-shadowless` from the root of the pack to `assets/fugue` in the repository. Plus, from inside the `bonus` folder in the pack, copy the folowing folders also to the `assets/fugue` folder:
```
animated
icons-24
icons-32
icons-shadowless-24
icons-shadowless-32
```

Now, from the Upscaled fugue folder, copy:
```
icons-2x
icons-shadowless-2x
overlays
```
to `assets/fugue-2x`. Make sure to remove the `-2x` suffix from the newly copied folders.

## Final result

<img width="664" height="518" alt="Icons directory layout" src="https://github.com/user-attachments/assets/d1bae3e8-b2f8-4eae-a3b0-4f07fb380817" />

# Installing dependencies

As mentioned in the README, the following dependencies must be installed:

- `pygdbmi`:  [A library to parse gdb mi output](https://cs01.github.io/pygdbmi/) and interact with gdb subprocesses
- `PySide6`: the [official Qt Widgets implementation](https://doc.qt.io/qtforpython-6/) for Python
- `loguru`: [Python logging](https://pypi.org/project/loguru/) made (stupidly) simple

The required libraries are also found in [requirements.txt](https://github.com/RepubblicaTech/SideGDB/blob/master/requirements.txt)

## pip

```
pip install pygdbmi PySide6 loguru
```

## Debian

```bash
sudo apt install python3-pyside6.{qtcore,qtgui,qtwidgets} python3-loguru
```

**`pygdbmi` isn't natively available on Debian. You might have to go the `pip install pygdbmi --break-system-packages` way. DO IT AT YOUR OWN RISK.**

## Arch Linux

```bash
sudo pacman -Syu pyside6 python-pygdbmi
```

## Fedora

```bash
sudo dnf install python3-pyside6 python3-pygdbmi
```