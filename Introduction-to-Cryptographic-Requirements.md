[**`Home`**](https://github.com/Digital-Platform-Services/My-NS-Account/wiki)

Securing communication between My NS Account and your application involves both digital signing and encryption. 

* **Signing** ensures the messages came from people or systems that we trust.
* **Encryption** is the process of encoding messages in order to ensure that the message is only accessed by authorized people or systems. 

In order to connect your application to My NS Account there are several cryptographic elements that need to be created. These elements ensure secure communication between My NS Account and your application (also known as a Relying Party (RP)).

## Request Signing/Encryption Certificates and Keystores

1. Download and complete a copy of our [My NS Account Certificate Signing Request Form](https://github.com/Digital-Platform-Services/My-NS-Account/wiki/Completing-a-Certificate-Signing-Request-Form)

2. [Generate CSR and Private Keys for Signing and Encryption Certificates](https://github.com/Digital-Platform-Services/My-NS-Account/wiki/Generate-CSR-and-Private-Keys-for-Signing-and-Encryption-Certificates)

3. Return both CSR files and the completed Certificate Signing Request Form to [NSIdentity@novascotia.ca](mailto:nsidentity@novascotia.ca)

Certificates, Private Keys and Keystores (JKS and PKCS12 formats) are usually turned around within 2 business days.

Certificates generated for _non-production_ integrations are not acceptable for use with _production_ integrations. Please request a separate set of cryptographic documents for production integrations.

***

### An IMPORTANT note about Private Keys

It is important that you **safeguard your private keys (.key files)**. 

Private keys must remain private. Unless specified, **do NOT transmit your private keys to us**. 

While private keys will be used by your application, they are not required when it comes to generating certificates.

Please take some time to consider the security of your private keys, specifically:

+ how private keys will be securely stored 
+ how will they be securely transmitted 
+ who will have access to them

**NEVER SHARE** your private keys. Never. Ever.