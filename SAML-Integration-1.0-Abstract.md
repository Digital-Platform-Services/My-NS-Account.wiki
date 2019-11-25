In order to connect to the Nova Scotia Login System (NSLS) there are several cryptographic elements that need to be created in order to ensure secure communication between the Identity Provider (IdP) and your application (also known as a relying party (RP)). 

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