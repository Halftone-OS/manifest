# Halftone OS

Android 17, built on Qualcomm's CodeLinaro (CLO) release.

| File | Contents |
| --- | --- |
| `system.xml` | the CLO release `LA.QSSI.17.0.r1-13600-qssi.0`, unmodified |
| `halftone.xml` | what we remove, replace or add |
| `pixel.xml` | Google apps, Pixel launcher, theme picker, clocks, font and sounds |
| `devices/` | one file per device, synced only when asked for |

## Set up your machine

You need a 64-bit Linux system, a case-sensitive filesystem and the packages
from Google's [setup guide](https://source.android.com/docs/setup/start/requirements),
plus `git-lfs`. Then set your name and email, which end up in every commit you make:

```bash
git lfs install
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Plan the disk space. Our own shallow copy has 35 GB in `.repo`, the checked out
files come on top of that, and the `out` folder of our builds grew to 226 GB.

### Install Repo

[Repo](https://source.android.com/docs/setup/reference/repo) downloads the many
Git projects Android is made of.

```bash
mkdir -p ~/.local/bin
export PATH=~/.local/bin:$PATH
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/.local/bin/repo
chmod a+x ~/.local/bin/repo
```

## Get the source

```bash
mkdir halftone
cd halftone
```

Pick **one** of the two, then sync.

### To build it: shallow

Only the newest state of every project. The fastest way, and the smallest.

```bash
repo init -u https://github.com/Halftone-OS/manifest -b seventeen --git-lfs --depth=1
```

### To work on it: full history

For maintainers, and for anyone who needs `git log`, `git blame`, merges or
cherry-picks. Takes far more time and space.

```bash
repo init -u https://github.com/Halftone-OS/manifest -b seventeen --git-lfs
```

Or stay shallow and get the history only where you work:

```bash
cd frameworks/base
git fetch --unshallow halftone seventeen
```

Use the name `git remote` shows, it is `halftone` for our projects and `clo-la`
for those of CodeLinaro.

### Sync

```bash
repo sync -c --no-tags --no-clone-bundle --optimized-fetch --prune -j$(nproc)
```

Run the same command again to update.

| Flag | What it does |
| --- | --- |
| `-c` | Fetches only the branch we use |
| `--no-tags` | Skips tags, CodeLinaro has thousands |
| `--no-clone-bundle` | Doesn't ask for bundles first, neither server has them |
| `--optimized-fetch` | Skips projects pinned to a commit you already have, makes updates quick |
| `--prune` | Removes branches that are gone on the server |
| `-j$(nproc)` | As many jobs as your processor has threads |

If the server refuses connections or the sync stops with errors, use fewer jobs,
such as `-j4`, and run it again. It goes on where it stopped.

> [!WARNING]
> `--force-sync` replaces projects that don't match the manifest any more. Work
> in them that you have not pushed can be lost.

### Save more space

| Add to `repo init` | What it does |
| --- | --- |
| `--depth=1` | No history |
| `--partial-clone --clone-filter=blob:limit=10M` | Keeps the history, but gets files over 10 MB only when they are needed. Use it instead of `--depth=1`. Git needs the internet for them later |
| `-g default,metroid` | Adds the Nothing Phone (3). Without it no device is synced |

One project or a few are enough? Name them:

```bash
repo sync -c --no-tags frameworks/base packages/apps/Settings
```

## Build

### Emulator

```bash
source build/envsetup.sh
lunch halftone_emulator-cp2a-userdebug
m
```

### Nothing Phone (3)

> [!IMPORTANT]
> Work in progress. It has not been booted on a phone yet, and this manifest
> does not have our recovery yet.

Sync with `-g default,metroid`. You also need files from your own stock dump,
which we don't publish. [The device tree](https://github.com/Vints-Does-Metroid/msm-Metroid-device)
explains how to get them.

```bash
source build/envsetup.sh
lunch halftone_Metroid-cp2a-userdebug
m updatepackage
```

## Send changes

We use pull requests on GitHub, `repo upload` does not work here.

```bash
repo start my-change packages/apps/Settings
cd packages/apps/Settings
# edit, then
git commit -a -s
git push git@github.com:YOUR_NAME/android_packages_apps_Settings.git my-change
```

Open the pull request against the branch `seventeen` of
[Halftone-OS](https://github.com/Halftone-OS). `frameworks/base` is a GitHub fork,
so choose Halftone-OS there by hand, GitHub suggests LineageOS.

Keep the author of commits you pick from somewhere else, and say where they are from.
