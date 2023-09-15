[**`Home`**](https://github.com/Digital-Platform-Services/My-NS-Account/wiki)

Using OpenSSL, generate private keys (._key_) and Certificate signing request files (._csr_): one for signing and one for encryption. 
 
1. If not installed, download and install OpenSSL

2. From a command prompt run the following command

```
>openssl req -out Signing.csr -new -newkey rsa:2048 -nodes -keyout privateKey-Sign.key -passout pass:<password> 
```
```
>openssl req -out Encryption.csr -new -newkey rsa:2048 -keyout privateKey-Enc.key -passout pass:<password>
```

3. When ready, send both CSR files and a copy of the completed [Certificate Signing Request Form](https://github.com/Digital-Platform-Services/My-NS-Account/wiki/Completing-a-Certificate-Signing-Request-Form) to [NSIdentity@novascotia.ca](mailto:nsidentity@novascotia.ca)

Certificates, Private Keys and Keystores (JKS and PKCS12 formats) are usually turned around within 2 business days.

### An IMPORTANT note about Private Keys

***

It is important that you **safeguard your private keys (.key files)**. 

Store your Signing and Encryption private key files and their passwords in a secure location.

Unless specified, **do NOT transmit your private keys to us**. 

Please take some time to consider the security of your private keys, specifically:

+ how private keys will be securely stored 
+ how will they be securely transmitted 
+ who will have access to them

**NEVER SHARE** your private keys. Never. Ever.

***

