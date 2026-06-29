> [!NOTE]
> This guide is for SideGDB `v0.3.0-alpha.2` and upwards. If you have downloaded `v0.3.0-alpha.1` or `v0.2.x`, check [this guide](https://github.com/RepubblicaTech/SideGDB/wiki/Setting-up-the-repository-(for-v0.3.0%E2%80%90alpha.1-or-v0.2.x)).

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
# Final structure
Below is the expected directory structure inside `assets`:

<img width="300" alt="fugue_setup" src="https://github.com/RepubblicaTech/SideGDB/blob/dev/repo_assets/fugue_setup.png?raw=true" />

> [!NOTE]
> Don't mind the README.txt and FILENAME.txt. You don't have to copy them.

# Done!
After that, you can go back to the main guide to (TODO)install the needed dependencies.