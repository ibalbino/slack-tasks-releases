# Ikidone (formerly Slack Tasks): installers and updates

This repository only holds the Ikidone installers. The source code is private.

Ikidone checks this repository for new versions (`latest.json` in the newest release) and
updates itself when you click **Update to Ikidone…** in its menu. Every update is signed, and the
app refuses files that aren't.

## Install

Open the [latest release](../../releases/latest) and download, for your computer:

- **Mac (Apple Silicon):** the `.dmg`, `Install-Ikidone.command` and `How-to-install-Mac.txt`
- **Windows:** the `-setup.exe`, `Install-Slack-Tasks-Windows.bat`, `install-windows.ps1` and
  `How-to-install-Windows.txt`. On Windows the files and the Start menu still say **Slack Tasks**,
  Ikidone's old name. It is the same app.

Put them in one folder and follow the How to install file.

## Check code

TFC posts a check code in Slack for each version. It proves the file you downloaded is the one
TFC published. The installer shows the file's code and asks for the one TFC posted: paste it. If
the two differ it installs nothing: delete the file and tell TFC support.

Check codes are posted only in TFC's Slack, never on this page.

## Guide

New to Ikidone? **[Start here](GUIDE.md)**: install, connect your apps and make your first Klaviyo
client report, on one page. It also says what leaves your computer, how an AI agent can read your
task list, and how to uninstall.
