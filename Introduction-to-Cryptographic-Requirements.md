[**`Home`**](https://github.com/Digital-Platform-Services/My-NS-Account/wiki)

Securing communication between My NS Account and your application involves both digital encryption and signing. 

* **Encryption** is the process of encoding messages in order to ensure that the message is only accessed by authorized people or systems. 
* **Signing** ensures the messages came from people or systems that we trust.

In order to connect your application to My NS Account there are several cryptographic elements that need to be created. These elements ensure secure communication between My NS Account and your application (also known as a Relying Party (RP)).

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