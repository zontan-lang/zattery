# Zattery

A charge limiter for Apple silicon MacBooks. On power, the MacBook stops charging at the upper bound you pick and
starts again only below the lower one, so the battery does not sit at 100% all day.

macOS 26.4 and later has its own Charge Limit in System Settings > Battery, from 80% to 100%. Zattery is for a
limit under 80%, and for a band: no charging until the lower bound. Zattery neither reads nor changes that setting.

The firmware holds the band in three SMC keys (`bfD0` upper, `bfE0` lower, `bfF0` switch). Zattery only writes those
three keys. It is written in [Zontan](https://github.com/zontan-lang/zontan).

**Pre-release.** Zattery has been verified on one Mac only: Mac16,8 with macOS 26.7.3. On another Mac it may
find that the keys are missing. In that case it says so and installs nothing. Please report your Mac (see
[Macs reported](#macs-reported)).

Needs: an Apple silicon Mac (arm64) with macOS 11 or later. You use it from its menu bar item or from a terminal.

## Install

With Homebrew:

```
brew install zontan-lang/tap/zattery
sudo zattery-setup install
```

Homebrew may first ask you to trust the tap. It prints the command to do that.

Without Homebrew, into a directory that only root can change:

```
curl -fLO https://github.com/zontan-lang/zattery/releases/download/v0.2.0/zattery-0.2.0-macos-arm64.tar.gz
curl -fLO https://github.com/zontan-lang/zattery/releases/download/v0.2.0/SHA256SUMS
shasum -a 256 -c SHA256SUMS
sudo mkdir -p /usr/local/zattery
sudo tar -xzf zattery-0.2.0-macos-arm64.tar.gz -C /usr/local/zattery --strip-components 1 --no-same-owner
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

It does not start the menu bar item: you start it yourself (see [The menu bar item](#the-menu-bar-item)).

It changes no key: the band stays as it is until you run `zattery hold` or `zattery off`. At the end it prints what
`zattery status` shows.

Run it as `sudo zattery-setup install` from your own shell. It finds `zattery` and `zattery-helper`
beside itself through the command sudo ran, and refuses to run from `sudo -s`, `sudo -i`, `sudo env` or a root
shell. It also refuses when `/Library/Application Support` is not owned by root or can be written by a group or
others.

Login Items in System Settings shows `zattery-helper` from "Unknown Developer": Zattery is signed ad hoc, not with an
Apple Developer ID. If you switch it off there, the helper stops re-applying your band; switching it on again restarts
the helper. `sudo zattery-setup install` run while it is switched off also starts the helper, but the switch still
shows off: switch it on so that both agree. It is Zattery's only entry there: the menu bar item is not started at
login.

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
zattery full                charge to 100% once, then hold the band again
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

### Charge to full once

`zattery full`, or `Charge to full once` in the menu, clears the band so that the Mac charges to 100%, and keeps
your band in the request. The band comes back the first time the menu bar item sees the Mac on battery after it saw
it on power. Use it the evening before a day away from power.

- macOS's own Charge Limit and Optimized Battery Charging still apply: with Charge Limit at 80%, the Mac stops at
  80%.
- "Once" ends at the first unplug the menu sees, whatever the percent: a cable pulled at 85% ends it.
- The menu looks each time 5 seconds pass with no pick and no change of the application in front, while the Mac is
  awake. Unplugged and plugged in again while asleep, the Mac stays on `full` until the next unplug.
- Only the menu of the user who installed Zattery brings the band back. With the menu not started or quit, with
  another user logged in, or with nobody logged in, `full` lasts until you run `zattery hold` again, and the Mac
  charges to 100% at every plug-in until then. `zattery status` shows the command to run.
- `zattery full` needs a band to come back to and the helper of the same version. Otherwise it says why, changes
  nothing and exits 1. `zattery hold` or `zattery off` ends a `full` at any time.

### The menu bar item

The item reads `Z 70–80` (the band you asked), `Z full` or `Z off`. A `!` after it means the helper has been silent
for more than three minutes or has stopped re-applying: run `zattery status` to see why. Just after a wake a `!` is
normal, as `zattery status` says.

Its menu shows the helper's last word (with a helper of another version: the command that updates it), then
`Hold 50–60%`, `Hold 70–80%`, `Hold 80–90%`, `Charge to full once`, `Off (no limit)` and `Quit Zattery menu`. A
pick writes your request to `wanted`, as the command does; the helper applies it within a few seconds. A band set
with `zattery hold` that is not one of the three is shown last, below `Quit`, so that no entry above it moves while
the menu is open. `Charge to full once` is checked while `full` is asked; with no band to come back to, or with a
helper of another version, picking it does nothing. After `Quit`, start it again with the line below.

Start it from Terminal under your own account, without `sudo`, after each login:

```
nohup zattery-menu >/dev/null 2>&1 &
```

Without Homebrew: `nohup /usr/local/zattery/zattery-menu >/dev/null 2>&1 &`. It keeps running after you close the
Terminal window, and until `Quit` or logout. It is not started at login, so that System Settings holds one switch for
Zattery, the helper's: grouping the helper and the item under one switch needs an Apple Developer ID.

The menu bar item has been run on macOS 26.7.3 only.

Another user of the Mac can start the item too. Only the user who installed Zattery can change the band from it; for
the others it shows the band, and its first line says so after a pick.

## Update

```
brew upgrade zattery
sudo zattery-setup install
```

Homebrew does not touch root's copy of the helper, so run the second line too. Your request is kept. A menu bar
item that was running keeps the old program: quit it and start it again. Without
Homebrew, unpack the new tarball over `/usr/local/zattery` as in Install, then run `sudo
/usr/local/zattery/zattery-setup install`.

## Remove

```
sudo zattery-setup remove
brew uninstall zattery
brew untap zontan-lang/tap
```

Keep this order: `remove` stops the helper, deletes its files and runs `zattery off`, so no band stays in the
firmware. A running menu bar item quits by itself within about 10 seconds. Without Homebrew: `sudo /usr/local/zattery/zattery-setup remove`, then `sudo rm -r /usr/local/zattery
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
zontan build --allow-desktop --allow-run=/usr/sbin/ioreg "--allow-read=/Library/Application Support/Zattery" "--allow-write=/Library/Application Support/Zattery/wanted" menu.zt -o zattery-menu
zontan build setup.zt -o zattery-setup
zontan test plan.zt && zontan test request.zt && zontan test menu_plan.zt && zontan test setup.zt
```

| Program | SHA-256 of 0.2.0 |
|---|---|
| `zattery` | `0fe90f56efc4c68b969244f252b1280081321d54990330a8ea804053a29a54bb` |
| `zattery-helper` | `ef30010ed60b2061caf6ebc6818898f38d164ab68400c151697cd076185e7d34` |
| `zattery-menu` | `1350a882d8b6bc91a8b3be297b964aa83cec000a41eb74186b686999b773f2ae` |
| `zattery-setup` | `ede9285b670a5427fc16e0b903e207bc6053e6adca92884b580de503c7d8dd7e` |

## How it works

| File | What it is |
|---|---|
| `zattery.zt` | `zattery`: reads the keys, asks the helper or writes the keys, reports |
| `helper.zt` | `zattery-helper`: the root daemon's loop |
| `menu.zt` | `zattery-menu`: the menu bar item's loop |
| `setup.zt` | `zattery-setup`: install and remove |
| `keys.zt` | reads and writes of the three keys, and their error messages |
| `request.zt` | reads `wanted` without following a link or reading past 65 bytes, and writes it |
| `plan.zt` | pure: the paths, the command words, the bounds, the bytes of each key, the order of the writes, the rule for another program's band, the rule for `zattery full`, the version |
| `menu_plan.zt` | pure: the item's title and entries, what each pick asks, the power source from the battery's `ExternalConnected` line in `ioreg`, the way back from `full` |

- `hold` writes switch off, upper, lower, switch on. The firmware never holds one bound of the old band beside one of
  the new. When the band is already held, nothing is written. `off` writes switch off, then both bounds 0. After
  every write the keys are read back, and a key that differs is reported by name.
- Each built program carries its run policy, which `zontan effects <program>` prints. `zattery` and
  `zattery-helper` may touch the three SMC keys, read the request directory and write one file in it: nothing else,
  no network, no other program. `zattery-menu` may use the menu bar, run `/usr/sbin/ioreg`, read the request
  directory and write `wanted`: no SMC key, no network. `zattery-setup` runs `id`, `launchctl`, `chown`, `stat` and
  `zattery`.
- `full` is the request line `full <lower> <upper>`. The helper clears the band for it as for `off`. While the
  request is `full`, the menu runs `ioreg -rn AppleSmartBattery -d1` each time 5 seconds pass with no pick and no change of the
  application in front: on power it adds the word `plugged` to the
  line, and on battery after that it writes `hold <lower> <upper>`. The mark is in the file, so a restart between
  the two loses nothing. The menu holds no SMC access and the helper runs no program: neither could do both halves.
- The helper reads at most 65 bytes of `wanted`. It leaves the firmware untouched for a link, a non-regular file, an
  empty file, more than 64 bytes, or a line other than `hold <lower> <upper>`, `full <lower> <upper>`, `full <lower>
  <upper> plugged` or `off`. Its answer goes to
  `applied`, with its version first.

The design and the measurements behind it are in Zontan's notes: `docs/notes/smc-charge.md`,
`docs/notes/zattery-publish.md` and `docs/notes/zattery-0.2.md`.

## Licence

Apache-2.0 WITH LLVM-exception, see `LICENSE`.
