Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files [UnlimitedJCEPolicyJDK8](https://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html)

we need to extract the zipped file into a directory of our choice – which contains two jar files: `local_policy.jar`, `US_export_policy.jar`

Finally, we need to look for the `{JAVA_HOME}/lib/security` folder and replace the existing policy files with the ones that we’ve extracted here.

> **Java KeyStores** (`*.jks, *.keystore, *.jceks, *.ks`)
> **PKCS #12 Keystores** (`*.pfx, *.p12`)
> **Bouncy Castle Keystores** (`*.bks, *.uber`)