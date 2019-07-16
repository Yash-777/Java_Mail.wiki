Rfc822Name is an ASN.1 X.400 generalName that is a string representing the RFC 822 eMailAddress (mail)
Rfc822Name Example:[ldapwiki](https://ldapwiki.com/wiki/Rfc822Name)
```
mail:amit@trustpoint.com
```

[X.509 Style Guide](https://www.cs.auckland.ac.nz/~pgut001/pubs/x509guide.txt), Image from [stack post](https://stackoverflow.com/a/20671427/5081877)

![](https://i.stack.imgur.com/yNwSg.png)

The parameter in the field “Subject Alternative Name" with the value "RFC822-Name="
must be completed with the communication address (specification of email address).
In this way, exactly one communication address must be specified. Multiple communication
addresses for the same certificate are not permissible.