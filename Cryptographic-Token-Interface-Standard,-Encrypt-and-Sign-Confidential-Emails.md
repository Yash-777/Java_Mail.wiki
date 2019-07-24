#### Cryptographic Token Interface Standard

> PKCS #1 [v1.5 RSA signature with MD2, MD5, SHA-1, SHA-256, SHA-384, SHA-512, RIPE-MD 128 or RIPE-MD 160](https://www.cryptsoft.com/pkcs11doc/v230/group__SEC__11__1__14__PKCS____1__V1__5__RSA__SIGNATURE__WITH__MD2____MD5____SHA__1____SHA__256____SHA__384____SHA__512____RIPE__MD__128__OR__RIPE__MD__160.html)

| Function | Key type | Input length (bits) | Output length (bits) |
| :-- | :-- | :-- | :-- |
| [C_Sign](https://www.cryptsoft.com/pkcs11doc/v230/pkcs11__all_8h.html#aC_Sign) | RSA private key | any | k |
| [C_Verify](https://www.cryptsoft.com/pkcs11doc/v230/pkcs11__all_8h.html#aC_Verify) | RSA public key	| any, k 2 | N/A |

Comparison of [cryptographic hash functions](https://en.wikipedia.org/wiki/Comparison_of_cryptographic_hash_functions)

SHA-2 (Secure Hash Algorithm 2) is a set of cryptographic hash functions designed by the United States National Security Agency (NSA).

Signature Algorithms sha-256RSA or sha-512RSA, hash Functions and their respective object identifiers.

| Hash Functions<br />Signature Hash Algorithm | Object Identifier<br />Signature Algorithm |
| :-- | :-- |
| SHA-256 | sha256WithRSAEncryption |
| SHA-384 | sha384WithRSAEncryption |
| SHA-512 | sha384WithRSAEncryption |

> NOTE: These certificates can be used up to the maximum certificate validity (max. three years) in market communication.

----

#### Encrypt and Sign Confidential Emails [Zertificon](https://www.zertificon.com/en/solutions/email-encryption-gateway)

> [Certificate signatures (vs) email signatures](https://www.zertificon.com/en/blog-en/2017/what-is-the-difference-between-certificate-signatures-and-email-signatures)

German Energy Sector: All newly issued certificates from 01/01/2019 onwards must be signed with RSASSA-PSS. In compliance with these regulations, email signatures may also be issued with certificates the certification authority signed with RSASSA-PKCS1-v1_5.

> [PKI Solutions](https://www.pkisolutions.com/pkcs1v2-1rsassa-pss/)

The following encoding applies to the exchange of public certificates:
  1) DER-encoded-binary X.509 (with file extension: .cer) or
  2) Base-64-encoded X.509 (with file extension: .cer).
	
When a certificate has been signed with PKCS #1 v2.1 signatures, you will see the Signature Algorithm listed as RSASSA-PSS. 

![](https://www.pkisolutions.com/media/rsassapss.png)

Basic Certificate Fields<sup>[RFC5280](https://tools.ietf.org/html/rfc5280#section-4.1)</sup> `signatureAlgorithm : AlgorithmIdentifier[RSASSA-PSS]`

Standalone CAs such as Root and Policy CAs [CAPolicy.inf](https://docs.microsoft.com/en-us/windows-server/networking/core-network-guide/cncg/server-certs/prepare-the-capolicy-inf-file)

#### PKI and password based encryption
Z1 Gateway is highly scalable and simple to integrate into existing email infrastructures with anti-spam and anti-virus solutions. The high-speed real-time processing and fail-over capabilities support mission critical environments & dovetail with business continuity planning.

<kbrd>PKI</kbwd> Public Key Infrastructure is a cryptography system based on X.509 digital certificates, commonly used for encrypted communication and authentication. [PKI client authentication](https://help.fortinet.com/fweb/602/Content/FortiWeb/fortiweb-admin/apply_pki_client_auth.htm)

----

 * [Structure of a MIME Message](https://docs.oracle.com/cd/E19957-01/816-6028-10/asd3j.htm)
 
 * [oracle.security.crypto.smime.SmimeMultipartSigned](https://docs.oracle.com/cd/B14099_19/idmanage.1012/b15567/oracle/security/crypto/smime/SmimeMultipartSigned.html)

 * [Generating and Verifying Signatures](https://docs.oracle.com/javase/tutorial/security/apisign/index.html)
 
