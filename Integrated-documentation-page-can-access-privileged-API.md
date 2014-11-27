### Disclosed

**Nov. 27, 2014**

### Summary

The documentation from the Mailvelope website https://www.mailvelope.com/help is integrated into the settings page of the Mailvelope browser extension. Due to access to a priviledged API the www.mailvelope.com web server or an attacker that is able to intercept the connection to the web server potentially can access the local keyring of the browser extension.

### Versions Affected

Mailvelope **v0.5.2** (Nov. 2012) - **v0.10.4** (Nov. 2014) on both browsers Chrome and Firefox

### Impact

The Mailvelope documentation page is only loaded into the context of the browser extension if the user manually navigates to this page in the Mailvelope settings. At the same time an attacker has to send a compromised documentation page to the browser extension to get access to the privileged API. We have no indication that our web server for www.mailvelope.com was compromised, which suggests that an attacker has to establish a man-in-the-middle attack to use this exploit. Access to private keys is limited to the password-protected armored file. 

### Solution

Update Mailvelope as soon as possible to v0.11.0. The Chrome Web Store will automatically deliver updates for Google Chrome. Firefox users have to manually update form https://addons.mozilla.org/firefox/addon/mailvelope/ or https://github.com/mailvelope/mailvelope/releases.