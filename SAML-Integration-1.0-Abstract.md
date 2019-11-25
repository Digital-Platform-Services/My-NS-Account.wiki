In order to connect to the Nova Scotia Login System (NSLS) there are several cryptographic elements that need to be created in order to ensure secure communication between the Identity Provider (IdP) and your application (also known as a relying party (RP)). 

***

# Process Overview

## Generate Private Keys and Certificate Signing Requests (CSRs)
Securing communication between the Nova Scotia Login Service (IdP) and your application (RP) involves both digital signing and encryption. Encryption is the process of encoding messages in order to ensure that the message is only accessed by authorized people or systems. Signing ensures that the messages are sent from people or systems that we trust.

## Private Keys
You will need to generate **2 private keys**.

## Public Certificates
Next, you will need to acquire **2 public certificates**. In order to acquire the two certificates, you will need to generate certificate signing requests (CSRs) and complete the Certificate Signing Request Form.

***

# About

## Private and Public Keys
The private key is a hexadecimal number that must be closely guarded. 
The private key is used initially to generate a Certificate Signing Request (CSR), and later to secure and verify connections using the certificates created per that request. 
The private key is also used to create a digital signature. 
A public key is created at the same time as the private key and can be openly distributed without compromising security.

## Public Certificates
A public certificate is an electronic document used to prove the ownership of a public key.

## Certificate Signing Requests
Certificate signing request (also CSR or certification request) is a message sent from an applicant to a certificate authority in order to apply for a digital identity certificate. 

## Public-Key Cryptography and Public Key Infrastructure
https://en.wikipedia.org/wiki/Public-key_cryptography
https://en.wikipedia.org/wiki/Public_key_infrastructure