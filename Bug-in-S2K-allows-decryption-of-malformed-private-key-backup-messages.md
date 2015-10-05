### Disclosed

**Oct. 5, 2015**

### Summary

A vulnerability in the S2K function of OpenPGP.js allows to produce a predictable session key without knowing the passphrase. An attacker is able to forge a private PGP key or a symmetrically encrypted PGP message that will decrypt regardless of the passphrase given.

### Versions Affected

Mailvelope **v1.0.0** (Aug. 2015) - **v1.1.0** (Oct. 2015) on both browsers Chrome and Firefox

### Impact

The vulnerability can be used to exploit the private key restore function of the Mailvelope client API. A rogue mail provider or an attacker that is able to establish an active MITM in the TLS connection between mail client and server can supply Mailvelope with a fake symmetrically encrypted PGP message with a fake private key. As authentication of the message is achieved on successful decryption with the 26 character long backup code and the fake message decrypts for any passphrase the private key is imported into the keyring of Mailvelope.

### Solution

Update Mailvelope to v1.2.0.