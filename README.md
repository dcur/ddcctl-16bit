# ddcctl-16bit

**Full-range brightness and contrast control for external monitors on macOS.**

If `ddcctl` won't turn your external monitor past half brightness, the monitor may use DDC/CI values above 255. This version reads and writes all 16 bits of each control value.

**Based on [ddcctl](https://github.com/kfix/ddcctl) by Joey Korkames (kfix).**

Modified by dcur (October 2026) to support full 16-bit DDC/CI values and improve error handling. Licensed under [GPLv3](LICENSE).

## Why 255 isn't always full brightness

On the LG 38GL950G, setting brightness to 255 only moved the on-screen slider to about halfway. Here's what happened when the monitor reported its maximum:

```text
                         High byte  Low byte
                       ┌──────────┬──────────┐
Monitor reply          │ 00000001 │ 11000010 │  = 450 (0x01C2)
                       └──────────┴──────────┘

Original ddcctl        (discarded)  11000010    = 194 (0xC2)
8-bit                      ✗           ✓

ddcctl-16bit            00000001    11000010    = 450 (0x01C2)
16-bit                     ✓           ✓
```

The original utility dropped the high byte on reads and couldn't represent values above 255 on writes. This version preserves both bytes in both directions.

| LG&nbsp;38GL950G | Original | This&nbsp;fork |
| --- | ---: | ---: |
| Value&nbsp;width | 8&nbsp;bits | 16&nbsp;bits |
| Storage&nbsp;limit | 255 | 65,535 |
| Reported&nbsp;max | 194 | 450 |
| Set&nbsp;and&nbsp;read&nbsp;450 | No | Yes |

The monitor still sets the limit for each control. If your monitor uses 0–100, the original utility can already represent that entire range.

## Quick start on macOS

Download the [universal ZIP](https://github.com/dcur/ddcctl-16bit/releases/download/v1.0.0/ddcctl-16bit-v1.0.0-macos-universal.zip) and its [SHA-256 checksum](https://github.com/dcur/ddcctl-16bit/releases/download/v1.0.0/ddcctl-16bit-v1.0.0-macos-universal.zip.sha256). The executable contains both Intel and Apple Silicon builds. You don't need Xcode or a system-wide installation.

In Terminal, open the folder containing both downloads. Verify the ZIP first. Continue only if the check prints `OK`.

```sh
shasum -a 256 -c ddcctl-16bit-v1.0.0-macos-universal.zip.sha256
```

```sh
unzip ddcctl-16bit-v1.0.0-macos-universal.zip
cd ddcctl-16bit-v1.0.0-macos-universal
```

The binary is ad-hoc signed, not signed with an Apple Developer ID or notarized by Apple. macOS may block the download from running. If that happens, [build from source](#build-from-source-optional) instead.

## Use

`-d 1` selects the first external display. Built-in displays are skipped. Read the current value and maximum for each control before changing it:

```sh
./ddcctl -d 1 -b '?'  # Brightness
./ddcctl -d 1 -c '?'  # Contrast
```

Values are **raw DDC values, not percentages**. On the tested LG 38GL950G, brightness 333 corresponded to 70 on the on-screen slider. The following settings are examples for that monitor. Use values within the ranges reported by yours.

```sh
./ddcctl -d 1 -b 333  # Set brightness
./ddcctl -d 1 -c 88   # Set contrast
./ddcctl -d 1 -b 10+  # Increase brightness by 10 raw units
./ddcctl -d 1 -b 10-  # Decrease brightness by 10 raw units
./ddcctl -h           # Show all options
```

## Optional system-wide install

**This can replace an existing `/usr/local/bin/ddcctl`.** To keep both versions, continue using `./ddcctl` or install this one under a different name.

```sh
sudo mkdir -p /usr/local/bin
sudo install -m 755 ./ddcctl /usr/local/bin/ddcctl
```

If `/usr/local/bin` is on your `PATH`, you can now use `ddcctl` from any directory.

## Build from source (optional)

Install the Xcode Command Line Tools if needed:

```sh
xcode-select --install
```

Then clone and build the release:

```sh
git clone --branch v1.0.0 https://github.com/dcur/ddcctl-16bit
cd ddcctl-16bit
make
cd bin/release
```

Run the [usage examples](#use) from this directory.

## Compatibility

The universal binary targets macOS 10.13 or later on Intel and macOS 11 or later on Apple Silicon. These are build targets, not a list of tested systems.

On an Intel MacBook Pro with an AMD Radeon GPU running macOS 26.7.3, this release read brightness and contrast from an **LG 38GL950G** and an **LG 32UL950-W**. They reported maximum brightness values of 450 and 100 respectively. Monitor control on Apple Silicon is untested.

This change fixes the value range, not the connection to the display. Your monitor must support DDC/CI, and your Mac, cable and any adapter or dock must pass those commands through. A failed read or a failure to send a write command returns a non-zero exit status.

Reports from other monitors are welcome in the issues. Include the monitor model and the reported maximum. Remove serial numbers and display UUIDs from diagnostic output before posting.
