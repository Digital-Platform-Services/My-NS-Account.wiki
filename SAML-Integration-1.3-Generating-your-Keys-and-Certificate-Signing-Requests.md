With the Toolkit loaded into your web browser, the next steps will show you how to generate private keys and certificate signing requests (CSRs). The Toolkit will generate 2 private keys and the 2 CSRs for you.

INSTRUCTIONS FOR HOW TO GENERATE AND SECURE PRIVATE KEYS

1. Select the **Generate Keys and CSRs** tab
2. Enter the **Common Name** of your application. This should be the name of your application, for example, _NS_Online_ or _NSOnlineDev_ or _Nova Scotia Online_
3. In the **Signing Key** section, enter a strong password for your **Key Password** and re-enter it in the following **Confirm Password** field
4. In the **Encryption Key** section, enter a strong password for your **Key Password** and re-enter it in the following **Confirm Password** field
5. Once the form is completed as per below, click **Generate**

![SAML Integration 1.3 Loading NS Metadata Toolkit-01](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.3%20Loading%20NS%20Metadata%20Toolkit-01.png?raw=true)





## Generate Private Keys and Certificate Signing Requests (CSRs)
Securing communication between the Nova Scotia Login Service (IdP) and your application (RP) involves both digital signing and encryption. Encryption is the process of encoding messages in order to ensure that the message is only accessed by authorized people or systems. Signing ensures that the messages are sent from people or systems that we trust.

## Private Keys
First, you will need to generate **2 private keys**.  



You should get a screen (below) noting that the Keys and CSRs were successfully generated and saved to your computer. It is important to keep these 2 private keys _secure_ (using a password and storing them in a secure location).




## Public Certificates
Next, you will need to acquire **2 public certificates**. In order to acquire the two certificates, you will need certificate signing requests (CSRs). 

INSTRUCTIONS FOR HOW TO GENERATE PUBLIC SIGNATURES.

These CSRs will need to be sent to the Digital Platform Services team who will use them to produce signed certificates for you. 

## About Private and Public Keys
The private key is a hexadecimal number that must be closely guarded. 
The private key is used initially to generate a Certificate Signing Request (CSR), and later to secure and verify connections using the certificates created per that request. 
The private key is also used to create a digital signature. 
A public key is created at the same time as the private key and can be openly distributed without compromising security.

## About Public Certificates
A public certificate is an electronic document used to prove the ownership of a public key.

## About Certificate Signing Requests
Certificate signing request (also CSR or certification request) is a message sent from an applicant to a certificate authority in order to apply for a digital identity certificate. 

## About Public-Key Cryptography and Public Key Infrastructure
https://en.wikipedia.org/wiki/Public-key_cryptography
https://en.wikipedia.org/wiki/Public_key_infrastructure