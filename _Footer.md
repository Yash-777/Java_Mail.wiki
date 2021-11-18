Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files [UnlimitedJCEPolicyJDK8](https://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html)<sup>[`C:\Softwares\JDK\jdk1.8.0_121\jre\lib\security`](https://www.oracle.com/java/technologies/javase-jce8-downloads.html)</sup>

we need to extract the zipped file into a directory of our choice – which contains two jar files: `local_policy.jar`, `US_export_policy.jar`<br />
Finally, we need to look for the **`{JAVA_HOME}/lib/security`** folder and replace the existing policy files with the ones that we’ve extracted here.

> **Java KeyStores** (`*.jks, *.keystore, *.jceks, *.ks`)
> **PKCS #12 Keystores** (`*.pfx, *.p12`)
> **Bouncy Castle Keystores** (`*.bks, *.uber`)

> [Baeldung.com](https://www.baeldung.com/java-bouncy-castle) Preparing Certificate And Private Key [Baeldung.cer, Baeldung.p12](https://github.com/eugenp/tutorials/tree/master/libraries/src/main/resources) (password = “password”)

> <img width="72" height="30" src="http://www.w3.org/Icons/w3c_home" alt="W3C"> [Symmetric Key encryption](https://www.w3.org/TR/xmlenc-core1-testcases/): The private keys and corresponding certificates are stored in files ending with ".p12". These are PKCS12 files with password `passwd`.

> #### [KeyStore Explorer](http://keystore-explorer.org/) <img height="30" width="30" alt="@kaikramer" src="https://avatars1.githubusercontent.com/u/7840192?s=60&amp;v=4"> <sup>[github](https://github.com/kaikramer/keystore-explorer)</sup> KeyStore Explorer is an open-source GUI replacement for the Java command-line utilities keytool and jarsigner.