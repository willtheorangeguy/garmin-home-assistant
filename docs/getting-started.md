# Getting started

## Prerequisites

You need [a supported watch](compatibility.md), Garmin Connect on a paired phone and access to WristLab Gateway v2. Ask the administrator for an HTTPS gateway address and a token scoped to `home-assistant`. If you manage the gateway, [prepare the source](configuration.md) first.

## Install

1. Extract [WLHome-Setup.zip](https://github.com/willtheorangeguy/garmin-home-assistant/releases/latest) on Windows. Use the included `COMPATIBILITY.md` to find your folder.
2. Copy `WLHome.prg` to `GARMIN/APPS`. Disconnect and let the watch register the app.
3. Run `Configure WLHome.cmd` from the extracted kit with [Java and the SDK](installation.md) installed. Enter the [gateway settings](configuration.md).
4. Reconnect and copy the generated `WLHome.SET` to `GARMIN/APPS/SETTINGS`. Disconnect and delete your local copy.

## First run

Open **WristLab Home** with the phone connected. Tap the footer to refresh. Look for the Power view and [open a row](usage.md). If the watch asks for credentials, [check the settings transfer](troubleshooting.md).
