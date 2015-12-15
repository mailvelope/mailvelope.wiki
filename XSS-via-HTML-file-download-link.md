### Disclosed

**Dec. 15, 2015**

### Summary

When Mailvelope presents a decrypted message to the user, MIME multipart messages are parsed into message parts and attachments are turned into links with the download attribute to corresponding blob URIs. Normally, the download attribute forces a download, independent of the MIME type. However, in Chrome, the “open in new tab” action in the context menu overrides the download attribute. An attack can be performed by forging a PGP message with a malicious payload. An attacker who is capable of leading the user into opening an attachment of such a message in a new tab, can get access to a priviledged API and therefore can access the local keyring of the browser extension. Access to private keys is limited to the password-protected armored file.

### Versions Affected

Mailvelope **v0.12.0** (Feb. 2015) - **v1.3.1** (Dec. 2015) only in the Chrome browser

### Solution

Update Mailvelope for Chrome as soon as possible to v1.3.2. The Chrome Web Store will automatically deliver updates for Google Chrome.