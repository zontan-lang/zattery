# Zattery

A charge limiter for Apple silicon MacBooks. On power, the MacBook stops charging at the upper bound you pick and
starts again only below the lower one, so the battery does not sit at 100% all day.

The firmware holds the band in three SMC keys (`bfD0` upper, `bfE0` lower, `bfF0` switch). Zattery only writes those
three keys. It is written in [Zontan](https://github.com/zontan-lang/zontan).

**Pre-release.** Zattery 0.1 has been verified on one Mac only: Mac16,8 with macOS 26.7.3. On another Mac it may
find that the keys are missing. In that case it says so and installs nothing. Please report your Mac (see
[Macs reported](#macs-reported)).

Needs: an Apple silicon Mac (arm64) with macOS 11 or later. There is no menu yet; you use Zattery from a terminal.

## Install

With Homebrew:

```
brew install zontan-lang/tap/zattery
sudo zattery-setup install
```

Homebrew may first ask you to trust the tap. It prints the command to do that.

Without Homebrew, into a directory that only root can change:

```
curl -fLO https://github.com/zontan-lang/zattery/releases/download/v0.1.0/zattery-0.1.0-macos-arm64.tar.gz
curl -fLO https://github.com/zontan-lang/zattery/releases/download/v0.1.0/SHA256SUMS
shasum -a 256 -c SHA256SUMS
sudo mkdir -p /usr/local/zattery
sudo tar -xzf zattery-0.1.0-macos-arm64.tar.gz -C /usr/local/zattery --strip-components 1 --no-same-owner
sudo /usr/local/zattery/zattery-setup install
sudo mkdir -p /usr/local/bin
sudo ln -s /usr/local/zattery/zattery /usr/local/bin/zattery
```

Keep `/usr/local/zattery`: `remove` runs `zattery off` from it.

`zattery-setup install`:

- runs `zattery status` first and refuses to install if it fails, for example on a Mac without the keys;
- copies the helper to `/Library/PrivilegedHelperTools/zattery-helper`;
- makes `/Library/Application Support/Zattery`, where `wanted` belongs to you;
- starts the helper through `/Library/LaunchDaemons/io.github.zontan-lang.zattery.helper.plist`.

It changes no key: the band stays as it is until you run `zattery hold` or `zattery off`. At the end it prints what
`zattery status` shows.

Run it as `sudo zattery-setup install` from your own shell. It finds `zattery` and `zattery-helper` beside itself
through the command sudo ran, and refuses to run from `sudo -s`, `sudo -i`, `sudo env` or a root shell. It also
refuses when `/Library/Application Support` is not owned by root or can be written by a group or others.

Login Items in System Settings shows `zattery-helper` from "Unknown Developer": Zattery is signed ad hoc, not with an
Apple Developer ID. If you switch it off there, the helper stops re-applying your band; switching it on again restarts
the helper. `sudo zattery-setup install` run while it is switched off also starts the helper, but the switch still
shows off: switch it on so that both agree.

### A risk the Homebrew path accepts

Homebrew's files (`/opt/homebrew`, its `bin` and `Cellar`) belong to you, not to root. So `sudo zattery-setup
install` runs a program that any process of yours could have replaced. It also copies a helper from there into root's
place, and runs `zattery status` and `zattery off` as root. A program on your account that swapped the helper in the
Cellar would run as root after your next install or upgrade. Homebrew cannot close this: every tool it installs that
you run with `sudo` has the same exposure. If that matters to you, use the path without Homebrew above, where root
owns every file it runs.

## Use

```
zattery status              the band the firmware holds now, what you asked, the helper's last word
zattery hold 80             stop at 80%, start again below 75%
zattery hold 70 80          stop at 80%, start again below 70%
zattery off                 no band: macOS's own charging settings decide again
```

- The upper bound is 50 to 100. The lower bound is at least 30 and at most 5 below the upper. With one number, the
  lower bound is the upper minus 5. Anything else is a usage error (exit 2) and touches no key.
- With the helper installed, `hold` and `off` need no `sudo`. They write your request to `wanted` and wait up to 10
  seconds for the firmware to hold it. Another user on the same Mac uses `sudo zattery`.
- The helper re-applies your band once a minute. It also re-applies after the firmware or a macOS update clears the
  keys. `off` is written once, when you ask, and the keys are then left to macOS.
- If another program writes a different band, the helper puts yours back once. The second time under the same
  request, it stops re-applying, and `zattery status` says "another program writes the charge keys; Zattery stopped
  re-applying". Remove that program, then run `zattery hold` again.
- `status` warns when the helper has been silent for more than three minutes. It also warns when the helper's
  version differs from the command's (after an update without `sudo zattery-setup install`).

## Update

```
brew upgrade zattery
sudo zattery-setup install
```

Homebrew does not touch root's copy of the helper, so run the second line too. Your request is kept. Without
Homebrew, unpack the new tarball over `/usr/local/zattery` as in Install, then run `sudo
/usr/local/zattery/zattery-setup install`.

## Remove

```
sudo zattery-setup remove
brew uninstall zattery
brew untap zontan-lang/tap
```

Keep this order: `remove` stops the helper, deletes its files and runs `zattery off`, so no band stays in the
firmware. Without Homebrew: `sudo /usr/local/zattery/zattery-setup remove`, then `sudo rm -r /usr/local/zattery
/usr/local/bin/zattery`.

If the programs are already gone, remove the rest by hand:

```
sudo launchctl bootout system/io.github.zontan-lang.zattery.helper
sudo rm /Library/LaunchDaemons/io.github.zontan-lang.zattery.helper.plist
sudo rm /Library/PrivilegedHelperTools/zattery-helper
sudo rm -r "/Library/Application Support/Zattery"
```

The firmware then keeps the last band until something writes the keys. To clear the band, install Zattery again and
run `zattery off`.

## Macs reported

| Model (`sysctl hw.model`) | macOS | Band held | A night asleep | A restart | Report |
|---|---|---|---|---|---|
| Mac16,8 | 26.7.3 | yes | | | the author |

To add your Mac, open an issue with the "Mac report" form. Zattery stays a pre-release until a second model holds a
band.

## Build from source

The release binaries are built from the tagged source by the Zontan compiler at commit
`2e9a44ea8e7936bfd47a0fc47fd7aaceafdf4610` (tag `v0.3.0`, built from a fresh clone). The same compiler gives the same
bytes on a Mac:

```
zontan build --allow-smc=bfD0,bfE0,bfF0 "--allow-read=/Library/Application Support/Zattery" "--allow-write=/Library/Application Support/Zattery/wanted" zattery.zt -o zattery
zontan build --allow-smc=bfD0,bfE0,bfF0 "--allow-read=/Library/Application Support/Zattery" "--allow-write=/Library/Application Support/Zattery/applied" --max-memory=16m helper.zt -o zattery-helper
zontan build setup.zt -o zattery-setup
zontan test plan.zt && zontan test request.zt && zontan test setup.zt
```

| Program | SHA-256 of 0.1.0 |
|---|---|
| `zattery` | `8b5c4bad4417f2bbafc718f1a78974227efcec6be35dba6b733a6c7a29585f1e` |
| `zattery-helper` | `57eaaa534d4409dd75d502e9b67f9a48840a4bb1f27656e25d3e2b70a9358b4a` |
| `zattery-setup` | `e31d383137c8812d6751d8e17ce574766b90c84b378a98cd127683ab97c1e49e` |

## How it works

| File | What it is |
|---|---|
| `zattery.zt` | `zattery`: reads the keys, asks the helper or writes the keys, reports |
| `helper.zt` | `zattery-helper`: the root daemon's loop |
| `setup.zt` | `zattery-setup`: install and remove |
| `keys.zt` | reads and writes of the three keys, and their error messages |
| `request.zt` | reads `wanted` without following a link or reading past 65 bytes |
| `plan.zt` | pure: the paths, the command words, the bounds, the bytes of each key, the order of the writes, the rule for another program's band, the version |

- `hold` writes switch off, upper, lower, switch on. The firmware never holds one bound of the old band beside one of
  the new. When the band is already held, nothing is written. `off` writes switch off, then both bounds 0. After
  every write the keys are read back, and a key that differs is reported by name.
- Each built program carries its run policy, which `zontan effects <program>` prints. `zattery` and
  `zattery-helper` may touch the three SMC keys, read the request directory and write one file in it: nothing else,
  no network, no other program. `zattery-setup` runs `id`, `launchctl`, `chown`, `stat` and `zattery`.
- The helper reads at most 65 bytes of `wanted`. It leaves the firmware untouched for a link, a non-regular file, an
  empty file, more than 64 bytes, or a line other than `hold <lower> <upper>` or `off`. Its answer goes to
  `applied`, with its version first.

The design and the measurements behind it are in Zontan's notes: `docs/notes/smc-charge.md` and
`docs/notes/zattery-publish.md`.

## Licence

Apache-2.0 WITH LLVM-exception, see `LICENSE`.
