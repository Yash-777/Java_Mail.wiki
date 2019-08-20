#### Root certificate<sup>[wiki](https://en.wikipedia.org/wiki/Root_certificate)</sup>

The role of root certificate as in the chain of trust.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d1/Chain_of_trust.svg/400px-Chain_of_trust.svg.png)

> [What is a Root CA?](https://knowledge.digicert.com/solution/SO9974.html)

A Symantec Root Certificate is self signed x.509 certificate that includes the signature from Symantec as the Certificate Authority which vouches for correctness of the data contained within the certificate.

Root CA's are implicitly trusted. They are pre-installed into web browsers and many web servers.

In certificate hierarchy, a subordinate Intermediate CA certificate will be issued by the Root CA to issue end-entity SSL certificate. This creates a chain of trust that begins at the Root CA, through the Intermediate CA and ending with the SSL certificate.

---

 * Gist [self-signed-certificate-with-custom-ca.md](https://gist.github.com/fntlnz/cf14feb5a46b2eda428e000157447309)
 * [Install a trusted root CA or self-signed certificate](https://success.outsystems.com/Support/Enterprise_Customers/Installation/Install_a_trusted_root_CA__or_self-signed_certificate)
 * IBM [Generate root CA key and certificate](https://www.ibm.com/support/knowledgecenter/en/SSZQDR/com.ibm.rba.doc/LD_rootkeyandcert.html)