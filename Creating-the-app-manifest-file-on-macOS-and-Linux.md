For the Mailvelope extension to successfully communicate with `gpgme`, an app manifest file is needed for the browser. It contains the path to the native messaging app `gpgme-json`, and the permitted browser extension IDs.

**Note:** If you're working on a system with **Apple Silicon Chip** please follow [this](https://github.com/mailvelope/mailvelope/wiki/Creating-app-manifest-file-on-macOS-(Apple-Silicon)) instructions.

After creating the app manifest file, return to [Steps after installation](https://github.com/mailvelope/mailvelope/wiki/Mailvelope-GnuPG-integration#steps-after-installation).

## Chrome

Create a file `gpgmejson.json` with the following content. Adjust `"path"` to the location of your `gpgme-json`.
```
{
  "name": "gpgmejson",
  "description": "JavaScript binding for GnuPG",
  "path": "/usr/bin/gpgme-json",
  "type": "stdio",
  "allowed_origins": ["chrome-extension://kajibbejlbohfaggdiogboambcijhkke/"]
}
```

For **macOS** store the file in: `~/Library/Application Support/Google/Chrome/NativeMessagingHosts/gpgmejson.json`

For **Linux:** `~/.config/google-chrome/NativeMessagingHosts/gpgmejson.json`

## Brave

Follow the instructions for Chrome for creating the `gpgmejson.json` file. 

**Please note:** As Brave supports Chrome extensions from the Chrome Web-Store it searches the `NativeMessagingHosts` directory of **Chrome** for the `gpgmejson.json` file. Therefore you should save your `gpgmejson.json` file into the Chrome file structure (and not the NativeMessagingHosts directory within the Brave file structure!).

For **macOS** store the file in: `~/Library/Application Support/Google/Chrome/NativeMessagingHosts/gpgmejson.json`

For **Linux:** `~/.config/google-chrome/NativeMessagingHosts/gpgmejson.json`
**Update 4/9/2024**: It seems that Brave started to behave different (at least on some distributions) and now uses the Brave file structure searching for the `gpgmejson.json` file. In this case please try:
`~/.config/BraveSoftware/Brave-Browser/NativeMessagingHosts/gpgmejson.json`


## Edge

Create a file `gpgmejson.json` with the following content. Adjust "path" to the location of your gpgme-json.
```
{
  "name": "gpgmejson",
  "description": "JavaScript binding for GnuPG",
  "path": "/usr/bin/gpgme-json",
  "type": "stdio",
  "allowed_origins": ["chrome-extension://dgcbddhdhjppfdfjpciagmmibadmoapc/"]
}
```

For **macOS** store the file in: `~/Library/Application Support/Microsoft Edge/NativeMessagingHosts/gpgmejson.json`

For **Linux:** `~/.config/microsoft-edge/NativeMessagingHosts/gpgmejson.json`

You may also check [here](https://learn.microsoft.com/en-us/microsoft-edge/extensions-chromium/developer-guide/native-messaging?tabs=v3%2Cwindows) about Edge dealing with `NativeMessagingHosts`.


## Firefox

Create a file `gpgmejson.json` with the following content. Adjust `"path"` to the location of your `gpgme-json`.

```
{
  "name": "gpgmejson",
  "description": "JavaScript binding for GnuPG",
  "path": "/usr/bin/gpgme-json",
  "type": "stdio",
  "allowed_extensions": ["jid1-AQqSMBYb0a8ADg@jetpack"]
}
```

For **macOS** store the file in: `~/Library/Application Support/Mozilla/NativeMessagingHosts/gpgmejson.json`

For **Linux:** `~/.mozilla/native-messaging-hosts/gpgmejson.json`



***
After creating the app manifest file, return to [Steps after installation](https://github.com/mailvelope/mailvelope/wiki/Mailvelope-GnuPG-integration#steps-after-installation).