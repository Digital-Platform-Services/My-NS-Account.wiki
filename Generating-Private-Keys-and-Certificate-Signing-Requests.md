[`Home`](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki)

### IMPORTANT

***
After completing these next steps, public/private key-pairs will be generated. 

It is important that you **safeguard your private keys**. Store private keys in a secure location.

**NEVER SHARE** your private keys. Never. Ever.

Private keys must remain private. Do not transmit your private keys to us. 

Please take some time to consider the security of your private keys. Specifically:

+ how private keys will be securely stored 
+ how will they be securely transmitted 
+ who will have access to them

***


### Generating Private Keys and Certificate Signing Requests

With the Toolkit loaded into your web browser, the next steps will show you how to generate private keys and Certificate signing requests (CSRs). The Toolkit will generate 2 private key (._key_) and 2 Certificate signing request (._csr_) files.

1. From the Toolkit, select the **Keys and CSRs** tab

2. Enter the **Common Name** of your application. This should be the name of your application, for example, _NS_Online_ or _NSOnlineDev_ or _Nova Scotia Online_

3. In the **Signing Key** section, enter a strong password for your **Key Password** and re-enter it in the following **Confirm Password** field. Ensure your Signing Key password is stored in a secure location.

4. In the **Encryption Key** section, enter a strong password for your **Key Password** and re-enter it in the following **Confirm Password** field. Ensure your Encryption Key password is stored in a secure location.

5. Once the form is completed as per below, click **Create Keys**: your browser initiate a .zip file download of both the Keys and CSRs. Save this file to your computer.

![Cryptography 2KEYS Client Tools](https://raw.githubusercontent.com/Digital-Platform-Services/Nova-Scotia-Login-Service/master/img/Cryptography-2KEYS-Client-Toolkit-01.png)

6. Next, open File Explorer (My Computer) and navigate to the folder where the .zip file was saved. 

![Cryptography private keys and CSR files](https://raw.githubusercontent.com/Digital-Platform-Services/Nova-Scotia-Login-Service/master/img/Cryptography-2KEYS-Client-Toolkit-02.png)

## Generated Files

Inside the zip file, you should now have 4 files: 

File Type | File Name Format | Usage
--- | --- | ---
Signing CSR | _AppName_-_UniqueID_-sign.csr | Request a certificate for signing
Signing	Private Key | _AppName_-_UniqueID_-sign.key | Digitally sign a SAML message 
Encryption CSR | _AppName_-_UniqueID_-enc.csr | Request a certificate for encrypting
Encryption Private Key | _AppName_-_UniqueID_-enc.key | Decrypting a SAML message

***

Remember, **it is critical to keep both private keys safe!** 

Store your Signing and Encryption private key files and their passwords in a secure location.

***

### Next

+ Complete the [Certificate Signing Request Form](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki/Completing-a-Certificate-Signing-Request-Form)

+ Create a Keystore: [JKS](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki/Creating-a-Keystore-(JKS)) or [PKCS12](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki/Creating-a-Keystore-(PKCS12))