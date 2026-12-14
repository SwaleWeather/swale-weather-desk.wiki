# Installation

## From the installer
1. Download the Windows installer from the project's Releases page or the website.
2. Run it and follow the steps. It adds Start Menu and Desktop shortcuts.
3. The installer is not code-signed. If Windows says **Windows protected your PC**, choose **More info**, then **Run anyway**, but only for a copy you downloaded from the official site or this repository.

## Build it yourself
1. Install [Node.js](https://nodejs.org) (LTS).
2. Download the source and extract it. Avoid OneDrive folders.
3. Double-click `build-installer.bat`. The first build downloads about 100 MB and takes a few minutes.
4. Run the installer that appears in the `dist` folder.

To try it without installing, use `run-without-installing.bat`.

## Updating
Run the new installer over the old one. Your widgets and settings are kept.

## Removing it
Windows Settings, then Apps, find Swale Weather Desk and choose Uninstall.
