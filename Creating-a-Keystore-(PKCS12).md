[**`Home`**](https://github.com/Digital-Platform-Services/My-NS-Account/wiki)

### About Keystores

KeyStores are repositories for organizing and storing cryptographic keys and certificates in a secure manner. These may take the form of a file, a key management application in your operating system, or a hardware token. This guide will focus on the file format of a keystore.

If you've already created a JKS keystore for use with your application, creating a PKCS12 keystore is _**not required**_ (optional).

## PKCS12 Format
This implementation of a keystore was developed by RSA Security LLC to support their RSA public key cryptosystem from which most of our public key infrastructure is based. It is used by many cryptographic implementations for storing keys and certificates. 

PKCS12 keystores are commonly used in ASP.Net and PHP.

### PKCS12 File Extensions

+ ._p12_ 
+ ._pfx_ 

### Before you start
The creation of a PKCS12 keystore requires a tool such as **OpenSSL**. For Windows you can download these binaries here:
https://wiki.openssl.org/index.php/Binaries

## Creating a PKCS12 keystore

To generate a PKCS12 keystore (containing the certificate and private key), follow these instructions:

1. Open a command prompt or terminal window

2. Run the following command for the **signing key** and **signing certificate**:

```
openssl pkcs12 -export -CSP "Microsoft Enhanced RSA and AES Cryptographic Provider" -out <XXX-pppp-container>.pfx -inkey <XXX-pppp-private>.key -in <xxx-pppp-certificate>.pem -passin pass:<PRIVATE-KEY-PASSWORD> -passout pass:<CONTAINER-PASSWORD>
```

Where: 

> XXX = Application Name
> 
> pppp = Purpose i.e. ` Sign ` for signing or ` Enc ` for Encryption


3. If asked for an Export password, use the **signing key** password

Next, repeat Step 2 and 3 for the encryption certificate, encryption key and encryption key password. This should result in a separate file for the signing and encryption keys/certificates.


## If you require...
 
### Both signing and encryption key/certificates in the same keystore

This is not typically done using OpenSSL and is presently not widely supported. 
Consider generating a private key / CSR with the dual purpose of signing and encryption and then use that key/certificate pair in a single PKCS12 container.

### An alias for your key/certificate pair
	
Add the argument below to the command in Step 2 where “alias” is your desired alias

` -name “alias” `

### Conversion of a ._cer_ file to a ._pem_ file

Run the following command: 

` openssl x509 -in certificate.cer -inform DER -out certificate.pem `

### Joining multiple certificates into one certificate chain file

Using Windows Powershell, run the following command:

` cat root_ca.pem sub_ca.pem >> certchain.pem `

### The trust chain added to your PKCS12 file

Run the following command to add the certificate chain to your keystore:

` openssl pkcs12 -export -in certchain.pem -out mykeystore.pfx `