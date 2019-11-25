What You Need
* Java Runtime Environment - https://www.java.com/en/download/
* NS Metadata Toolkit - [NS_Metadata_Toolkit.jar](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/NS_Metadata_Toolkit.jar)	
* NSLS Connectivity Form - [NSLS Connectivity Form.xlsm](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/Nova%20Scotia%20RFC%20Forms.xlsm)

Optional 
* Metadata Template - [Metadata Template.xml](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/Metadata%20Template.xml)

# Process Overview

## Generate Private Keys and Certificate Signing Requests (CSRs)
Securing communication between the Nova Scotia Login Service (IdP) and your application (RP) involves both digital signing and encryption. Encryption is the process of encoding messages in order to ensure that the message is only accessed by authorized people or systems. Signing ensures that the messages are sent from people or systems that we trust.

## Private Keys
You will need to generate **2 private keys**.

## Public Certificates
Next, you will need to acquire **2 public certificates**. In order to acquire the two certificates, you will need to generate certificate signing requests (CSRs) and complete the Certificate Signing Request Form.