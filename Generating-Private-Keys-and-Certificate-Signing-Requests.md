[`Home`](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki)

**IMPORTANT**

After completing these next steps, public/private key-pairs will be generated. It is important that you safeguard your private keys. Store private keys in a secure location. 


***

**NEVER SHARE** your private keys. Never. Ever.

***


### Generating your Certificate Signing Requests and Private Keys

With the Toolkit loaded into your web browser, the next steps will show you how to generate private keys and Certificate signing requests (CSRs). The Toolkit will generate 2 private key (._key_) and 2 Certificate signing request (._csr_) files.

1. From the Toolkit, select the **Generate Keys and CSRs** tab

2. Enter the **Common Name** of your application. This should be the name of your application, for example, _NS_Online_ or _NSOnlineDev_ or _Nova Scotia Online_

3. In the **Signing Key** section, enter a strong password for your **Key Password** and re-enter it in the following **Confirm Password** field

4. In the **Encryption Key** section, enter a strong password for your **Key Password** and re-enter it in the following **Confirm Password** field

5. Once the form is completed as per below, click **Generate**


![SAML Integration 1.3 Loading NS Metadata Toolkit-01](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.3%20Loading%20NS%20Metadata%20Toolkit-01.png?raw=true)


After clicking 'Generate' you should get a message noting both the Keys and CSRs were successfully generated and saved to your computer.


![SAML Integration 1.3 Loading NS Metadata Toolkit-02](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.3%20Loading%20NS%20Metadata%20Toolkit-02.png?raw=true)

Next, open File Explorer (My Computer) and navigate to the folder noted on the screen. The folder should be:  
> C:\Users\<Username>\2K-Toolkit\

![SAML Integration 1.3 Loading NS Metadata Toolkit-03](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.3%20Loading%20NS%20Metadata%20Toolkit-03.png?raw=true)

## Generated Files

Inside the folder, you should now have 4 files: 

File Type | File Name Format | Usage
--- | --- | ---
Signing CSR | _AppName_-_UniqueID_-sign.csr | Request a certificate for signing
Signing	Private Key | _AppName_-_UniqueID_-sign.key | Digitally sign a SAML message 
Encryption CSR | _AppName_-_UniqueID_-enc.csr | Request a certificate for encrypting
Encryption Private Key | _AppName_-_UniqueID_-enc.key | Decrypting a SAML message

### Important
**It is important to keep both private keys safe!** Store your private key files and their passwords in a secure location. 

## Next Steps
[Complete the NSLS Connectivity Form (CSR)](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki/1.4-SAML-Integration-%E2%80%93-Completing-a-CSR-Form) and send it, along with both CSR files to the Digital Platforms Team for processing.