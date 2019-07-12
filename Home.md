 * [Send Mail to multiple Recipients in java](https://stackoverflow.com/a/54218890/5081877)

---

 * [Self StackPost - Cipher suite](https://stackoverflow.com/a/49556107/5081877)

> SocketFactory « Default handshaking protocols « To avoid SSLException use https.protocols system property. 

A [cipher suite](https://www.thesslstore.com/blog/cipher-suites-algorithms-security-settings/) is a collection of symmetric and asymmetric encryption algorithms used by hosts to establish a secure communication in Transport Layer Security (TLS) / Secure Sockets Layer (SSL) network protocol.
<br />Ciphers are algorithms, more specifically they’re a set of steps for both performing encryption as well as the corresponding decryption.

 A cipher suite specifies one algorithm for each of the following tasks:

 * Key exchange
 * Bulk encryption
 * Message authentication

![](https://www.scip.ch/labs/images/cipher_suite.png)
```java
System.setProperty("https.protocols", "SSLv3");
// (OR)
System.setProperty("https.protocols", "TLSv1");
```