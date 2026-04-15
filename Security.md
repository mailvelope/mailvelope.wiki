### Security Audits

* **Feb. 2025**: [Security Audit of Mailvelope by 0xche](https://mailvelope.com/pdf/0xche_mailvelope_report_V3.pdf)
* **Feb. 2019**: [Security Audit of Mailvelope by SEC Consult](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/Studies/Mailvelope_Extensions/Mailvelope_Extensions_pdf.html) (BSI)
* **Feb. 2017**: Security Audit of Mailvelope by Cure53 (Posteo)
* **Dec. 2015**: Security Audit of Mailvelope by Cure53 (1und1)
* **Jul. 2015**: Security Audit of Mailvelope API by Cure53 (1und1)
* **Dec. 2014**: Security Audit of Mailvelope API by Cure53 (1und1)
* **Oct. 2014**: Pentest Mailvelope integrated editor by Cure53 (1und1)
* **May  2014**: [Penetration test of Firefox add-on](https://www.mailvelope.com/pdf/Mailvelope-iSEC-Final-v1.2.pdf) by iSECpartners (OTF)
* **Feb. 2014**: [Security audit of OpenPGP.js](https://github.com/openpgpjs/openpgpjs/wiki/Cure53-security-audit) by Cure53 (OTF)
* **Feb. 2013**: [Penetration test of Chrome extension](https://cure53.de/pentest-report_mailvelope.pdf) by Cure53 (OTF)

### Fixed vulnerabilities

* **Signature Spoofing Vulnerability in Mailvelope via OpenPGP.js**. _(fixed in Mailvelope v6.1.0)_ [Security advisory](https://github.com/mailvelope/mailvelope/wiki/Security-Advisory:-Signature-Spoofing-Vulnerability-in-Mailvelope-via-OpenPGP.js)
* **Clickjacking ([CVE-2019-9147](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2019-9147))**. _(fixed in Mailvelope v3.1.0)_
* **Missing Message and Key Validity Checks ([CVE-2019-9148](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2019-9148))**. _(fixed in Mailvelope v3.3.0)_
* **Private Key Operations Require no User Interaction ([CVE-2019-9149](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2019-9149))**. _(fixed in Mailvelope v3.3.0)_
* **Key Import User Interaction Bypass ([CVE-2019-9150](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2019-9150))**. _(fixed in Mailvelope v3.3.0)_
* **XSS via HTML file download link**. _(fixed in Mailvelope v1.3.2)_ [Detailed analysis](https://github.com/mailvelope/mailvelope/wiki/XSS-via-HTML-file-download-link)
* **Bug in S2K allows decryption of malformed private key backup messages**. _(fixed in Mailvelope v1.2.0)_ [Detailed analysis](https://github.com/mailvelope/mailvelope/wiki/Bug-in-S2K-allows-decryption-of-malformed-private-key-backup-messages)
* **Integrated documentation page can access privileged API**. _(fixed in Mailvelope v0.11.0)_ [Detailed analysis](https://github.com/mailvelope/mailvelope/wiki/Integrated-documentation-page-can-access-privileged-API)
* **EME PKCS1 v1_5 padding bug in OpenPGP.js**. _(fixed in Mailvelope v0.8.0)_ [Detailed analysis](https://github.com/mailvelope/mailvelope/wiki/Analysis-of-EME-PKCS1-v1_5-padding-bug-in-OpenPGP.js-in-the-case-of-Mailvelope) and [blog post](https://www.mailvelope.com/blog/release-v0.8.0).