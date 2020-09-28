Setup Guide for Outlook 2010 for sending encrypted and signed email

 * [Secure messages by using a digital signature](https://support.microsoft.com/en-us/office/secure-messages-by-using-a-digital-signature-549ca2f1-a68f-4366-85fa-b3f4b5856fc6#:~:text=Digitally%20sign%20all%20messages,to%20outgoing%20messages%20check%20box.)
 * [Encrypt email messages](https://support.microsoft.com/en-us/office/encrypt-email-messages-373339cb-bf1a-4509-b296-802a39d801dc) with Certificates and Algorithms.
 * [Send a digitally signed or encrypted message](https://support.microsoft.com/en-us/office/send-a-digitally-signed-or-encrypted-message-a18ecf7f-a7ac-4edd-b02e-687b05eff547)
 
 * [IdenTrust](https://www.identrust.com/sites/default/files/resources/identrust-sign-encrypt-emails-outlook_0.pdf): Using a Digital Certificate in Microsoft® Outlook 2010 or Later to Digitally Sign and Encrypt Emails
 
 ![](https://filestore.community.support.microsoft.com/api/images/032b1c16-78cf-429a-9606-b91edac1b201)

---

> Algorithms and key lengths for S / MIME

The following algorithms and keys with the specified key lengths are to be used 20:
 - Signature:<br />
    ▪ Hash function (hash algorithm): SHA-256 or SHA-512 (according to IETF RFC 5754).<br />
    ▪ Signature algorithm: RSASSA-PSS (according to IETFRFC 4056). Key length of the RSA keys used at least 2048 bits.
 - Encryption:<br />
    ▪ Content encryption: AES-128 CBC, AES-192 CBC or AES-256 CBC (according to IETF RFC 3565).<br />
    ▪ Key encryption: RSAES-OAEP (according to IETF RFC 8017). The key encryption has hash functions as parameters. Here SHA-256 or SHA-512 are to be used. Key length of the RSA keys used at least 2048 bits.
 