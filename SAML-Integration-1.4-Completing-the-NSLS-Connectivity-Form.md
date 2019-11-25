i.	Open NS Connectivity Form.xlsm in Excel
You may encounter the following message. Please click Enable Editing.
 

Where this Excel workbook contains macros, you will need to click Enable Content to allow macros to run.
 

ii.	The form we will need is the Certificate Signing Request Form (CSR) for the Test environment. 
Please also add the name of your application here. 
 

Once completed, click Create Form to generate the form.

iii.	This should bring you to the CSR Workbook in a worksheet named CSR-<Env>-<AppName>
Complete this form with your application and contact information.
The Certificate Type will be One Signing and One Encryption Certificate unless you have a specific need otherwise. 
 

iv.	Save and close the Workbook.

h.	Send the Signing CSR, Encryption CSR and the completed NS Connectivity Form to Digital Platform Services at:

DigitalPlatformServices@NovaScotia.ca

The timeframe for turnaround on generating the Certificates are as follows: 

<Insert Timeframes Here>

i.	The DPS will return to you 2 Certificates, one for signing and one for encryption. 



***


# Process Overview

## Generate Private Keys and Certificate Signing Requests (CSRs)
Securing communication between the Nova Scotia Login Service (IdP) and your application (RP) involves both digital signing and encryption. Encryption is the process of encoding messages in order to ensure that the message is only accessed by authorized people or systems. Signing ensures that the messages are sent from people or systems that we trust.

## Private Keys
First, you will need to generate **2 private keys**.  

## Public Certificates
Next, you will need to acquire **2 public certificates**. In order to acquire the two certificates, you will need certificate signing requests (CSRs). 

These CSRs will need to be sent to the Digital Platform Services team who will use them to produce signed certificates for you. 

Contact: [DigitalPlatformServices@novascotia.ca](mailto:DigitalPlatformServices@novascotia.ca)


***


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