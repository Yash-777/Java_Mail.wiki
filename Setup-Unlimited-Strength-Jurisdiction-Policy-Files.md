#### Setup Unlimited Strength Jurisdiction Policy Files <sup>[baeldung.com](https://www.baeldung.com/java-bouncy-castle)</sup>
The standard Java installation is limited in terms of strength for cryptographic functions, this is due to policies prohibiting the use of a key with a size that exceeds certain values e.g. 128 for AES.

To overcome this limitation, we need to configure the unlimited strength jurisdiction policy files.

In order to do that, we first need to download the package by following this [**link**](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html). Afterwards, we need to extract the zipped file into a directory of our choice – which contains two jar files:
 * local_policy.jar 
 * US_export_policy.jar

Finally, we need to look for the **`{JAVA_HOME}/lib/security`** folder and replace the existing policy files with the ones that we’ve extracted here.

Note that in **Java 9**, we no longer need to download the policy files package, setting the crypto.policy property to unlimited is enough:

```java
Security.setProperty("crypto.policy", "unlimited");
```
Once done, we need to check that the configuration is working correctly:
```java
int maxKeySize = javax.crypto.Cipher.getMaxAllowedKeyLength("AES");
System.out.println("Max Key Size for AES : " + maxKeySize);
```
As a result:

```
Max Key Size for AES : 2147483647
```

Based on the maximum key size returned by the getMaxAllowedKeyLength() method, we can safely say that the unlimited strength policy files have been installed correctly.

If the returned value is equal to 128, we need to make sure that we’ve installed the files into the JVM where we’re running the code.