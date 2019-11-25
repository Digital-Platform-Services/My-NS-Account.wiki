With the Toolkit loaded into your web browser, the next steps will show you how to generate private keys and a certificate signing request.

## Generate Private Keys and Certificate Signing Requests (CSRs)
Securing communication between the Nova Scotia Login Service (IdP) and your application (RP) involves both digital signing and encryption. Encryption is the process of encoding messages in order to ensure that the message is only accessed by authorized people or systems. Signing ensures that the messages are sent from people or systems that we trust.

## Private Keys
First, you will need to generate **2 private keys**.  It is important to keep these 2 private keys **secure** both in a secure location but also with a password. 

INSTRUCTIONS FOR HOW TO GENERATE AND SECURE THE PRIVATE KEYS
The NS Metadata Toolkit will generate the 2 private keys and the 2 CSRs for you.

## Public Certificates
Next, you will need to acquire **2 public certificates**. In order to acquire the two certificates, you will need certificate signing requests (CSRs). 

INSTRUCTIONS FOR HOW TO GENERATE THE DIGITAL SIGNATURES.

These CSRs will need to be sent to the Digital Platform Services team who will use them to produce signed certificates for you. 

## About Private Keys
The private key is a hexadecimal number that must be closely guarded. 
The private key is used initially to generate a Certificate Signing Request (CSR), and later to secure and verify connections using the certificates created per that request. 
The private key is used to create a digital signature. 

## About Public Keys
A public key is created at the same time as the private key and can be openly distributed without compromising security.

## About Certificate Signing Requests
Certificate signing request (also CSR or certification request) is a message sent from an applicant to a certificate authority in order to apply for a digital identity certificate. 

## About Public Certificates
A public certificate is an electronic document used to prove the ownership of a public key.

## About Public-Key Cryptography and Public Key Infrastructure
https://en.wikipedia.org/wiki/Public-key_cryptography
https://en.wikipedia.org/wiki/Public_key_infrastructure