#### Keytool and KeyStore

> Server certificates may be ["self-signed"](https://www.oracle.com/technetwork/java/sslnotes-150073.txt)

[KeyStore Explorer](http://keystore-explorer.org/): Generate [Self-Sign the Certificate](https://docs.oracle.com/cd/E19476-01/821-0506/using-the-jks-key-manager-provider.html) using following commands: with [X.500 Distinguished Names](https://docs.oracle.com/javase/1.5.0/docs/tooldocs/solaris/keytool.html#DName)

```
D:/Yash>keytool -genkey -alias MyServer -keyalg RSA -validity 1825 -keystore "D:/Yash/MyServe
r.jks" -storetype JKS -keypass password -storepass password -dname "CN=myserver.com,OU=My Company Na
me,O=My Organization,L=My Location,ST=My State,C=My Country Short Code"
Picked up _JAVA_OPTIONS: -Xmx512M
keytool error: java.lang.Exception: Key pair not generated, alias <MyServer> already exists

D:/Yash>keytool -genkey -alias MyServer2 -keyalg RSA -validity 1825 -keystore "D:/Yash/MyServ
er.jks" -storetype JKS -keypass password -storepass password -dname "CN=myserver.com,OU=My Company N
ame,O=My Organization,L=My Location,ST=My State,C=My Country Short Code"
Picked up _JAVA_OPTIONS: -Xmx512M
```

From the above `MyServer.jks` file holds two certificates with Unique alias names.

![](https://keystore-explorer.org/images/mac_sign.png)

---

#### KeyStore Explorer [Features](https://keystore-explorer.org/features.html)

#### Export certificates in a variety of formats (X.509, PKCS #7, PKI Path, SPC).

Export Length: Head Only/Entire Chain

| Export Format | PEM | File<br />File Type | Foramt |
| :-- | :--: | :--: | :-- |
| X.509 | PEM | (*.cer)<br />Security Certificate | [`-----BEGIN CERTIFICATE----- ... -----END CERTIFICATE-----`] |
| PKCS#7 | PEM | (*.p7b)<br />PKCS#7 Certificates | [`-----BEGIN PKCS7----- ... -----END PKCS7-----`] |
| PKCS#7 | PEM | (*.p7b)<br />PKCS#7 Certificates | [`-----BEGIN PKCS7----- ... -----END PKCS7-----`] |
| PKI |  | (*.pkipath))<br />PKIPATH File | [`...`] |
| SPC |  | (*.spc))<br />PKCS#7 Certificates | [`...`] |

 
#### Public Key Export (*,pub) `FileType: Microsoft Publisher Document`

KeyStore Explorer can export the public keys of Key Pair and Trusted Certificate entries in OpenSSL (SubjectPublicKeyInfo) format. 

alias.pub PEM format [`-----BEGIN PUBLIC KEY----- ... -----END PUBLIC KEY-----`]

#### Export private keys as PKCS #8(*.pkcs8), Microsoft PVK(*.pvk), OpenSSL(*.key).
```
alias.key PEM format [-----BEGIN RSA PRIVATE KEY----- ... -----END RSA PRIVATE KEY-----]
alias.pkcs8 PEM format [-----BEGIN PRIVATE KEY----- ... -----END PRIVATE KEY-----]
alias.pkv [...]signed message for Key Type:[Exchange, Signed]
```

> [The cacerts Certificates File](https://docs.oracle.com/javase/6/docs/technotes/tools/windows/keytool.html#KeyStore%20Implementation)

---

### [Configuring Security Between Clients and Servers](https://docs.oracle.com/cd/E19476-01/821-0506/configuring-security.html)

> Public Key Cryptography Standards (PKCS)
<sup>[wiki](https://en.wikipedia.org/wiki/PKCS)</sup>: These are a group of public-key cryptography standards devised and published by RSA Security LLC, starting in the early 1990s. The company published the standards to promote the use of the cryptography techniques to which they had patents, such as the RSA algorithm, the Schnorr signature algorithm and several others.


> RSA (Rivest–Shamir–Adleman)<sup>[wiki](https://en.wikipedia.org/wiki/RSA_(cryptosystem))</sup> is one of the first public-key cryptosystems and is widely used for secure data transmission. In such a cryptosystem, the encryption key is public and it is different from the decryption key which is kept secret (private).

> Java Cryptography Extension (JCE) [Unlimited Strength Jurisdiction Policy Files 8 Download](https://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html)