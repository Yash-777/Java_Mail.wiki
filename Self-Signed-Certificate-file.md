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

> [The cacerts Certificates File](https://docs.oracle.com/javase/6/docs/technotes/tools/windows/keytool.html#KeyStore%20Implementation)

