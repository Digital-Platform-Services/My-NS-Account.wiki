[**`Home`**](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki)

Securing communication between the Nova Scotia Login Service (NSLS) and your application involves both digital encryption and signing. 

* **Encryption** is the process of encoding messages in order to ensure that the message is only accessed by authorized people or systems. 
* **Signing** ensures the messages came from people or systems that we trust.

In order to connect your application to the NSLS there are several cryptographic elements that need to be created. These elements ensure secure communication between the NSLS and your application (also known as a Relying Party (RP)).

## What you need

Using the [2Keys Client Tools application](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki/2Keys-Client-Tools), you'll be able to:

* generate **Private Keys** and **Certificate Signing Requests** (CSRs): one of each for digital signing and encryption
* create a **Keystore** ([JKS](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki/Creating-a-Keystore-(JKS)) or [PKCS12](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki/Creating-a-Keystore-(PKCS12)))
*  **sign** and **validate** your application's metadata file (whether you're using SAML 2.0 or OIDC 1.0)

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