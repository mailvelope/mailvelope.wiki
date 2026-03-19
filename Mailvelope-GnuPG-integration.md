
Since Mailvelope v3.0 you have the option to choose between using OpenPGP.js (default) and a native GnupGP backend. In most cases this has to be installed on your system before it can be found and used by Mailvelope. After installation of Mailvelope, OpenPGP preferences (Dashboard -> Options -> General) will therefore look as follows:
<img width="1189" alt="PGP_preferences_new_install" src="https://github.com/mailvelope/mailvelope/assets/16149393/7c6b7e1d-1ecd-49de-a7fa-f2c5eeba8fb7">


This page contains installation instructions for GnuPG integration on different operating systems and browsers. It also serves as a knowledge collection for debugging if anything should not work as expected. Feel free to report any difficulties in setting up GnuPG [here](https://github.com/mailvelope/mailvelope/issues) to help us keeping this wiki correct and up to date.

## Necessary components (all Operating Systems)

Mailvelope uses [native messaging](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Native_messaging) to connect to `gpgme-json` which is an optional package of `gpgme` (GnuPG made Easy).

For a successful integration, the following is required:
* Mailvelope (min. version 5.0) is installed in the browser 
* GnuPG (min. version 2.4.0) is installed on the system
* `gpgme` (min. version 1.19.0) is installed on the sytem
* For the Mailvelope extension to successfully communicate with `gpgme`, an “app manifest file” `(gpgmejson.json)` is needed by your browser. The contents of his file and its location differ depending on the browser you use. For details see instructions [here](https://github.com/mailvelope/mailvelope/wiki/Creating-the-app-manifest-file-on-macOS-and-Linux).

## Installation of GnuPG and `gpgme`



### Windows

Download and install the newest version of [Gpg4win](https://www.gpg4win.de/index.html). It has all the required components for integration with Mailvelope. Installation of `gpgme` is included when installing Gpg4win.

**Please note:** the option _"browser integration"_ must be checked during the installation setup. This process will also create and register the app manifest files for Firefox and Chrome. If Gpg4win should be already installed on the system without browser integration, then a re-installation with a current version of Gpg4win would be the most comfortable way to setup the browser integration.

**Brave Browser:**

As the manifest file for Brave is currently (6/16/2023) not registered automatically during the installation of Gpg4win you can follow these [instructions](https://blog.rac.me.uk/2022/06/15/getting-mailvelope-working-on-brave-browser/) to register the `gpgmejson.json` file manually.


***


### macOS

For installing GnuPG and `gpgme` you need the package manager [Homebrew](https://brew.sh/). If Homebrew is not installed on your system yet, install it following the instructions on their website or here on [GitHub](https://mac.install.guide/homebrew/3.html).

To install `gpgme` with the help of Homebrew use the terminal command: `brew install gpgme`
If GnuPG is not already installed on your system this will install GnuPG too.

Once you have installed `gpgme` and GnuPG successfully, follow the instructions [here](https://github.com/mailvelope/mailvelope/wiki/Creating-the-app-manifest-file-on-macOS-and-Linux) on how to create and where to put the app manifest file depending on your browser.

#### Configure pinentry for Mailvelope

The default GnuPG installation via Homebrew uses a terminal-based pinentry program for passphrase entry. Since Mailvelope communicates with GnuPG through native messaging (not a terminal), this default pinentry cannot work and you will see an error:

> Inappropriate ioctl for device

To fix this, install `pinentry-mac`, which provides a native macOS dialog for passphrase entry:

```bash
brew install pinentry-mac
```

Then configure GnuPG to use it. Open (or create) the file `~/.gnupg/gpg-agent.conf` and add the following line:

**Apple Silicon Macs (M):**
```
pinentry-program /opt/homebrew/bin/pinentry-mac
```

**Intel Macs:**
```
pinentry-program /usr/local/bin/pinentry-mac
```

If you are unsure which path to use, run `which pinentry-mac` in your terminal.

Finally, restart the GnuPG agent to apply the change:

```bash
gpgconf --kill gpg-agent
```

After this, Mailvelope will be able to prompt for your passphrase through a native macOS dialog window.

***


### Linux

Install `gpgme`. How to do this in your distribution might vary. Search for `libgpgme` within your distribution or in third party repositories. If GnuPG is not already installed on your system this will install GnuPG too.
Once you have installed `gpgme` and GnuPG successfully, follow the instructions [here](https://github.com/mailvelope/mailvelope/wiki/Creating-the-app-manifest-file-on-macOS-and-Linux) on how to create and where to put the app manifest file depending on your browser.


***


## Steps after installation

After successful installation the preferred encryption backend can be set in the Mailvelope App -> Options -> General.

Chrome will ask for your permission: Click on "Allow us to check availability" and confirm permission by within the popup shown by Chrome.

You should now be able to toggle between OpenPGP.js and GnuPG as shown below: 


![](files/OpenPGP_prefs.png)

Additionally, you will now be able to choose between the "Main Keyring" and the GnuPG keyring in the top right corner of the Mailvelope Key Management Screen (Main Menu -> Key Management):

![](files/GnuPG_keyring_selection.png)

# Debugging

If GnuPG is not found by Mailvelope, try the following steps. Please report any difficulties in setting up GnuPG [here](https://github.com/mailvelope/mailvelope/issues) to help us keeping this wiki correct and up to date.

## On installation, Mailvelope states 'GnuPG is not available', although it is installed.

After finishing the above-shown steps according to your operating system and browser try the following:
* Close and reopen your browser
* Firefox: Go to `about:addons`. Use the toggle on the right beneath the three dots to disable and enable Mailvelope again.
* Chrome/Brave: Go to `chrome://extensions/`. Use the toggle in the Mailvelope card to disable and enable Mailvelope again.
* Make sure your manifest file is named `gpgmejson.json`, in accordance with the name property therein.


## [Windows] Is `gpgme-json` installed and properly configured?

If the browser integration is installed, the NativeMessaging app consists of three parts described below. If it is not integrated, the second and third parts are missing.
Currently (as of Gpg4win 3.1.7) the browser integration is not checked by default (see the reasons described in the gnupg [bug tracker](https://dev.gnupg.org/T4297) )

1. the binary `gpgme-json.exe`, (installed alongside gp4win, usually in a directory like (`C: \Program 
 Files(x86)\gpg4win\bin\`).
 To test this binary, you can open it in a terminal (e.g. Windows PowerShell) in interactive debugging mode:
 ```
 & 'C:\Propgram Files(x86)\Gpg4win\bin\gpgme-json.exe' -i
 ```
 The simplest way to test is just one of these commands:
 - `{"op": "version"}` (followed by two returns) will give information on the backend used.
 - `{"op": "keylist"}` (followed by two returns) will get a simple key listing actually using the backend.
 - Please note, as it is a program not primarily intended for humans, commands are in json format (thus the 
 double return, the curly brackets and the quotes). The interface can be exited with `ctrl-C`

2. The second part is the registry entries so that browsers can find the native app. The path to the definitions 
 are:
 - `HKEY_LOCAL_MACHINE/SOFTWARE/Google/Chrome/NativeMessagingHosts/gpgmejson`
 - `HKEY_LOCAL_MACHINE/SOFTWARE/Mozilla/NativeMessagingHosts/gpgmejson`
 If these entries are not given, or the file specified there is not to be found, the browser cannot use the native 
 messaging app.

3. the `gpgme-chrome.json`/`gpgme-mozilla.json` definition files.
 The location is specified in the regedit entries specified above. These short json files define the interface as 
 viewed for the browser:
 - How the app is called, where it is, and which extensions are allowed to use it. Currently, it comes with the 
 Mailvelope extension id only.
 - For debugging, this id could be checked if it matches the correct id.


## [macOS Apple Silicon]  It works when my browser is started by terminal command, but not when it is launched from the dock

If this should be the case you also need to add the path where you put your gpgme-json to launchd:

```sudo launchctl config system path /opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin```

```sudo launchctl config user path /opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin```

Then restart the system.
