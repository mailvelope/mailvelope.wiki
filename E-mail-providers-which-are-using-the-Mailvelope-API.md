This document lists all providers which implement the [Mailvelope API][mailvelope_api]. Note that you can basically use Mailvelope with any mail provider, but using a mail provider, where you can use the API, has several advantages like a better usability and additional features.

## Implementation
You can find the official list of providers Mailvelope cooperates with [on the Mailvelope website][mailvelope_coop].

Provider                               | Implementation                            | help/support/doc             | Included in Mailvelope by default
-------------------------------------- | ----------------------------------------- | ---------------------------- | ---------------------------------
[1und1 De-Mail][1und1_demail_1]        | proprietary                               | N/A                          | [yes][1und1_demail_2]
[GMX De-Mail][gmx_demail_1]            | proprietary                               | N/A                          | [yes][gmx_demail_2]
[GMX][gmx_1]                           | proprietary                               | [www.gmx.net][gmx_2]         | [yes][gmx_3]
[Mailvelope Demo][mailvelopedemo_1]    | N/A                                       | N/A                          | [yes][mailvelopedemo_2]
[Posteo][posteo_1]                     | [roundcube plugin, open-source][posteo_2] | [posteo.de][posteo_3]        | [yes][posteo_4]
[Roundcube Webmail][roundcube_1] v1.2  | open-source (GPL)                         | [roundcube.net][roundcube_2] | not possible
[T-Systems De-Mail][tsystems_demail_1] | proprietary                               | N/A                          | [yes][tsystems_demail_2]
[Telekom De-Mail][telekom_demail_1]    | proprietary                               | N/A                          | [yes][telekom_demail_2]
[WEB.DE De-Mail][webde_demail_1]       | proprietary                               | N/A                          | [yes][webde_demail_2]
[Web.de][webde_1]                      | proprietary                               | [produkte.web.de][webde_2]   | [yes][webde_3]

## Features
You can test all features [on the Mailvelope demo site][mailvelope_api_demo].

Provider                               | Encryption | Decryption | Signing | Setup guide | Encrypt attachments | Import public keys              | Saving drafts | Private key backups
-------------------------------------- | ---------- | ---------- | ------- | ----------- | ------------------- | ------------------------------- | ------------- | -------------------
[1und1 De-Mail][1und1_demail_1]        | yes        | N/A        | N/A     | N/A         | N/A                 | N/A                             | N/A           | N/A
[GMX De-Mail][gmx_demail_1]            | yes        | N/A        | N/A     | N/A         | N/A                 | N/A                             | N/A           | N/A
[GMX][gmx_1]                           | yes        | yes        | N/A     | yes         | yes                 | from internal directory         | N/A           | yes
[Mailvelope Demo][mailvelopedemo_1]    | yes        | yes        | yes     | yes         | yes                 | manually                        | yes           | yes
[Posteo][posteo_1]                     | yes        | yes        | no      | no          | yes                 | [from DNS/OPENPGPKEY][posteo_5] | no            | no
[Roundcube Webmail][roundcube_1]       | yes        | yes        | N/A     | N/A         | yes                 | N/A                             | N/A           | no
[T-Systems De-Mail][tsystems_demail_1] | yes        | N/A        | N/A     | N/A         | N/A                 | N/A                             | N/A           | N/A
[Telekom De-Mail][telekom_demail_1]    | yes        | N/A        | N/A     | N/A         | N/A                 | N/A                             | N/A           | N/A
[WEB.DE De-Mail][webde_demail_1]       | yes        | N/A        | N/A     | N/A         | N/A                 | N/A                             | N/A           | N/A
[Web.de][webde_1]                      | yes        | yes        | N/A     | yes         | yes                 | from internal directory         | N/A           | yes

## Contribute
If you find a mistake, want to add a provider or want to correct some information, feel free to do so. Especially the `N/A` parts show you where information is missing.  
Please link directly to the source if there is one and place a links as references at the bottom of the markdown file. Also keep it readable in plain-text by using spaces to format the tables. Generally using a tool for tidying markdown code such as [tidy-markdown](https://github.com/slang800/tidy-markdown) is recommend. Additionally you should sort the tables by the provider name in alphabetical order.

[mailvelope_web]: https://www.mailvelope.com
[mailvelope_github]: https://www.mailvelope.com
[mailvelope_api]: https://mailvelope.github.io/mailvelope/
[mailvelope_api_demo]: https://demo.mailvelope.com/manual
[mailvelope_coop]: https://www.mailvelope.com/coop
[1und1_demail_1]: https://de-mail.1und1.de
[1und1_demail_2]: https://github.com/mailvelope/mailvelope/blob/master/common/res/defaults.json#L92-L101
[gmx_1]: https://www.gmx.net
[gmx_2]: https://www.gmx.net/produkte/sicherheit/pgp
[gmx_3]: https://github.com/mailvelope/mailvelope/blob/master/common/res/defaults.json#L4-L14
[gmx_demail_1]: https://de-mail.gmx.net
[gmx_demail_2]: https://github.com/mailvelope/mailvelope/blob/master/common/res/defaults.json#L102-L112
[mailvelopedemo_1]: https://demo.mailvelope.com
[mailvelopedemo_2]: https://github.com/mailvelope/mailvelope/blob/master/common/res/defaults.json#L146-L156
[posteo_1]: https://posteo.de
[posteo_2]: https://github.com/posteo/show_pgp_mime
[posteo_3]: https://posteo.de/en/blog/new-posteo-webmail-interface-can-find-public-keys
[posteo_4]: https://github.com/mailvelope/mailvelope/blob/master/common/res/defaults.json#L69-L79
[posteo_5]: https://posteo.de/en/blog/new-posteo-public-key-directory
[roundcube_1]: https://roundcube.net
[roundcube_2]: https://roundcube.net/news/2015/11/23/roundcube-webmail-1.2-beta-out-now/
[telekom_demail_1]: https://www.de-mail.t-online.de
[telekom_demail_2]: https://github.com/mailvelope/mailvelope/blob/master/common/res/defaults.json#L113-L123
[tsystems_demail_1]: https://www.de-mail.t-systems.de
[tsystems_demail_2]: https://github.com/mailvelope/mailvelope/blob/master/common/res/defaults.json#L124-L134
[webde_1]: https://web.de/
[webde_2]: https://produkte.web.de/sicherheit/pgp/
[webde_3]: https://github.com/mailvelope/mailvelope/blob/master/common/res/defaults.json#L15-L25
[webde_demail_1]: https://de-mail.web.de
[webde_demail_2]: https://github.com/mailvelope/mailvelope/blob/master/common/res/defaults.json#L135-L145
