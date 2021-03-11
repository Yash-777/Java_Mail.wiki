#### Download/Export SSL certificate form chrome

Windows
![](https://github.com/Yash-777/Java_Mail/blob/master/GoogleChromeExportSLLCert.png?raw=true)

[MAC](https://stackoverflow.com/a/59466184/5081877)

#### [Sending and Reading Messages Using JavaMail](https://docs.oracle.com/cd/E18930_01/html/821-2418/fwfiy.html)

 * [How to send emails and avoid them being classified as spam?](https://serverfault.com/questions/48428/how-to-send-emails-and-avoid-them-being-classified-as-spam)

> Please use [MXtoolBox](https://mxtoolbox.com/) to have a test for your MX records. `Test mail server SMTP (port 25)`

> Mail Server: Connection issue

```
javax.mail.MessagingException: Could not connect to SMTP host: mail.corporate.online, port: 25;
  nested exception is:
	java.net.SocketException: Permission denied: connect
	at com.sun.mail.smtp.SMTPTransport.openServer(SMTPTransport.java:1282)
	at com.sun.mail.smtp.SMTPTransport.protocolConnect(SMTPTransport.java:370)
	at javax.mail.Service.connect(Service.java:275)
```	

> Mail Server send Mail to ToAddress Mail Server: 

```
Caused by: javax.mail.SendFailedException: Invalid Addresses;
  nested exception is:
	com.sun.mail.smtp.SMTPAddressFailedException: 550 5.1.2 unknown host or domain: myaccount@corporate.online;
```
	
This means that our mail server was not able to locate the mail server for `corporate.online` (mail.corporate.online) in the Internet's domain name service (DNS). If it can't be found in the DNS, the mail server can't connect to the target mail server to deliver the message. 

#### [keytool - Key and Certificate Management Tool](https://docs.oracle.com/javase/6/docs/technotes/tools/windows/keytool.html)



#### [KeyStore Explorer](http://keystore-explorer.org/) <img height="20" width="20" alt="@kaikramer" src="https://avatars1.githubusercontent.com/u/7840192?s=60&amp;v=4"> <sup>[github](https://github.com/kaikramer/keystore-explorer)</sup>

KeyStore Explorer is an open-source GUI replacement for the Java command-line utilities keytool and jarsigner. KeyStore Explorer presents their functionality, and more, via an intuitive graphical user interface.

> [Java Cryptography Extension (JCE)](https://n8felton.wordpress.com/2015/06/22/creating-a-java-keystore-jks-for-papercut-with-keystore-explorer/)

<img src="https://n8felton.files.wordpress.com/2015/06/2015-06-22_165557.png">

#### Oracle: [Notes for use of SSL with JavaMail](https://www.oracle.com/technetwork/java/sslnotes-150073.txt)

When using `SSL/TLS`, it's important to ensure that the server you connect to is actually the server you expected to connect to, to prevent "**man in the middle**" attacks on your communication. Use Trust Manager/Trusted Certificates.

> Trusted Certificates

To establish an SSL/TLS connection, the JavaMail client must be able
to verify that the security certificate presented by the server
it is connecting to is "trusted" by the client.  Trusted certificates
are maintained in a Java keystore file on the client.  The J2SE
SDK "keytool" command is used to maintain the keystore file.

There are two common approaches for verifying server certificates.
The first approach is probably most common for servers accessible to
partners outside a company.  The second approach is probably most
common for servers used within a company.

1. Server certificates may be signed be a well-known public
   **Certificate Authority** (TrustedRoot CA [`.pfx`](https://pki.atos.net/trustcenter/en/pki-services/ssl-certificates), `.p12`).  The default Java keystore file contains
   the public keys of well-known Certificate Authorities and can
   verify the server's certificate by following the chain of
   certificates signing the server's certificate back to one of
   these well known CA certificates.

   In this case the client doesn't need to manage certificates
   explicitly but can just use the default keystore file.

2. Server certificates may be "**self-signed**" (`.jks`).  In this case there is
   no chain of signatures to use in verifying the server's certificate.
   Instead, the client will need the server's certificate in the
   client's keystore file.  The server's certificate is imported into
   the keystore file once, using the keytool command, and after that
   is used to verify connections to the server.  A single keystore file
   may contain certificates of many servers.

   In this case the client will need to set the appropriate System
   properties to point to the client's keystore file containing the
   trusted certificate.  These properties can be set when invoking
   the "java" command, or can be set programmatically.  For example,
    ```java
	java -Djavax.net.ssl.trustStore=$HOME/.keystore ...
    ```

> Server Identity Check

RFC 2595 specifies addition checks that must be performed on the server's certificate to ensure that the server you connected to is the server you intended to connect to.  This reduces the risk of "`man in the middle`" attacks.  For compatibility with earlier releases of JavaMail, these additional checks are disabled by default.  We
strongly recommend that you enable these checks when using SSL.
<br />
To enable these checks, set the `"mail.<protocol>.ssl.checkserveridentity" property to "true"`.


---

**Generate the Client & Server certificates** <sup>[Spring Boot Client authentication demo](https://github.com/Yash-777/boot-two-way-ssl-example)</sup>

Note that when using Tomcat as the embedded servlet container, you can’t have the keystore file inside your jar/war, they need to be on the filesystem. If you want to run this example using tomcat copy the server.jks to a folder and reference that folder instead of classpath:server.jks

From the project root:
```
keytool -genkeypair -alias serverkey -keyalg RSA -dname "CN=Server,OU=Spring team,O=Pivotal,L=Ave of Americas,S=NY,C=US"
     -keypass s3cr3t -keystore server.jks -storepass s3cr3t
keytool -genkeypair -alias clientkey -keyalg RSA -dname "CN=Client,OU=Spring team,O=Pivotal,L=Ave of Americas,S=NY,C=US"
     -keypass s3cr3t -keystore client.jks -storepass s3cr3t
```
Export Client and server certificates
```cmd
keytool -exportcert -alias clientkey -file client-public.cer -keystore client.jks -storepass s3cr3t
keytool -exportcert -alias serverkey -file server-public.cer -keystore server.jks -storepass s3cr3t
```
Import client certificate onto server keystore (and vice versa)
```cmd
keytool -importcert -keystore server.jks -alias clientcert -file client-public.cer -storepass s3cr3t -noprompt
keytool -importcert -keystore client.jks -alias servercert -file server-public.cer -storepass s3cr3t -noprompt
```
You now have two keystore files, one for the server with a client cert, and one for the client with a server cert.

During the authentication using client certs, the client send its certificate to the server that needs to have it on its keystore to accept the connection. The client needs the server cert because we are using self signed certs and the http client would not accept a certificate that was not signed by a known CA.


----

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