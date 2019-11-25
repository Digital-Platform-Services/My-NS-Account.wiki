KeyStores are repositories for organizing and storing cryptographic keys and certificates in a secure manner. These may take the form of a file, a key management application in your operating system, or a hardware token. This guide will focus on the file format of a keystore.
 
## Java KeyStore (JKS) Format

This Java implementation of a keystore is used in the NS Metadata Toolkit and is required in later sections of this guide to sign a metadata file.
 
## Creating a Java KeyStore

1. Open the NS Metadata Toolkit (localhost:8080 see section 1) 

2. Select the Create JKS or P12 File section, you should see the page below [AppName][UniqueID]-sign.pem

![SAML Integration 1.5 Keystores-01](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.5%20Keystores-01.png?raw=true)

3. In the Signing Key and Certificate section

a.	In the Key row, click Browse and select the Signing Key (*-sign.key) from Section 1a
b.	In the Key password row, enter the Signing Key password from Section 1b
c.	In the Certificate row, click Browse and select the Signing Certificate (*sign.pem) from Section 3a

4.	In the Encryption Key and Certificate section
a.	In the Key row, click Browse and select the Encryption Key (*-enc.key) from Section 1a
b.	In the Key password row, enter the Encryption Key password from Section 1b
c.	In the Certificate row, click Browse and select the Encryption Certificate (*sign.pem) from Section 3a

5.	In the Container details section
a.	Leave the Container Type as Java KeyStore
b.	In the Container containing key and certificate pairs for both Signing and Encryption
i.	Enter a password for the container in Container Password section
ii.	Re-enter the same password in the Confirm Password section
6.	Once the form is completed as per below, click Create
 

You should get a screen (below) noting that the Keys and CSRs were successfully generated and saved to your computer 

 

7.	Open File Explorer (My Computer) and navigate to the folder noted 

The folder should be: 

C:\Users\<Username>\2K-Toolkit\

 

Inside the folder, you should see a new JKS file
