On Apple Silicon, paths for `gpgme-json` are different. The `gpgmejson.json` app manifest file therefore looks slightly different. 

For example the app manifest file for Chrome would look like this:

```
{
    "name": "gpgmejson",
    "description": "Integration with GnuPG",
    "path": "/opt/homebrew/bin/gpgme-json",
    "type": "stdio",
    "allowed_origins": [
        "chrome-extension://kajibbejlbohfaggdiogboambcijhkke/"
    ]
}
```



