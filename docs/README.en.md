# Samsung Firmware Monitor: User Guide

[한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Home](../README.md)

**Version:** 0.3.13 · **Platform:** Windows x64 · **Distribution:** executable and documentation; source code is not published.

![Samsung Firmware Monitor English interface](../screenshot-en.png)

## Overview

Search Samsung Galaxy devices by product name or model number, then narrow results by sales region. For a selected model and CSC (region or carrier code), the app queries AP/PDA, CSC and CP builds, Android version, release date and security patch date. Official update history, security notices and CVE/SVE links may be available. A model and CSC can be added to a watch list.

## How to use it

1. Download Samsung.Firmware.Monitor.0.3.13.exe from [Releases](https://github.com/M26Pershing90mm/Samsung-Firmware-Monitor/releases/tag/v0.3.13). Compare its SHA-256 with the value below before running it.
2. Under **Find devices**, enter a name such as S24 or a model number such as SM-S928N, then choose **Search**.
3. Select the sales region and the result with the **exact model number** of your device.
4. Choose a matching **CSC** or enter it directly. Devices with the same product name may have different CSCs by region or carrier.
5. Select **Firmware lookup** to see AP/PDA, CSC and CP/modem builds, Android version, release date and security patch date.
6. Expand **Official update history** to read version changes. Follow **Official changelog**, **CVE/SVE lookup** or **Samsung security notice** links when available.
7. Add the selected model and CSC to the watchlist. Manage entries under **Watchlist**. The top bar also has **Language**, **Theme** and **Settings** controls.

Check the model and CSC in your device settings if uncertain. A query result may differ from software installed on the device. A patch date alone does not establish that a specific vulnerability has been fixed; consult the applicable official notice and build. This app does not install or flash firmware.

## File verification

- File size: 9,172,480 bytes
- MD5: 7b4f99a14e1a8e103b1af4bdf46c1fbd
- SHA-1: c3a27987d878272f2908246134a349495130366f
- SHA-256: 5e18bbbd6d32fcbdcebffa2e6b3f7387956263ef59f94a058bb90d319b3f5fe1
- [VirusTotal report](https://www.virustotal.com/gui/file/5e18bbbd6d32fcbdcebffa2e6b3f7387956263ef59f94a058bb90d319b3f5fe1/detection): 2 of 68 engines flagged the file in the analysis viewed on 2026-12-04. Results may change; this count alone neither proves safety nor establishes malicious behavior.

This is an unofficial tool, unaffiliated with Samsung. Optional support: [Ko-fi](https://ko-fi.com/sakai38666).

