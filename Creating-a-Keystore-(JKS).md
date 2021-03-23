[**`Home`**](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki)

### About Keystores

KeyStores are repositories for organizing and storing cryptographic keys and certificates in a secure manner. These may take the form of a file, a key management application in your operating system, or a hardware token. This guide will focus on the file format of a keystore.

If you've already created a PKCS12 keystore for use with your application, creating a JKS keystore is _**not required**_ (optional).

## Java KeyStore (JKS) Format

This Java implementation of a keystore is used in the NS Metadata Toolkit and is required in later sections of this guide to sign a metadata file.
 
## Creating a Java KeyStore

1. Run the **2Keys Clent Tools** (http://localhost:8080/) 

2. Select the **Create Container** menu item (along the top of the page).

![SAML Integration 1.5 Keystores-01](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.5%20Keystores-01.png?raw=true)

3. **Signing Key and Certificate** section
   + In the **Key** row, click **Browse** and select the Signing Key (*-sign.key) file 
   + In the **Key password** row, enter the Signing Key password 
   + In the **Certificate** row, click **Browse** and select the Signing Certificate (*sign.pem / *sign.crt) 

4. In the **Encryption Key and Certificate** section
    + In the **Key** row, click **Browse** and select the Encryption Key (*-enc.key)
    + In the **Key** password row, enter the **Encryption Key** password
    + In the **Certificate** row, click **Browse** and select the Encryption Certificate (*enc.pem / *sign.crt)

5. In the **Container details** section
    + Leave the **Container Type** as **Java KeyStore**
    + In **the Container containing key and certificate pairs for both Signing and Encryption**
        + Enter a password for the container in **Container Password** section
        + Re-enter the same password in the **Confirm Password** section

6. Once the form is completed as per below, click **Create**.

![SAML Integration 1.5 Keystores-02](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.5%20Keystores-02.png?raw=true)

You should get a screen (below) noting that the Keys and CSRs were successfully generated and saved to your computer. 

![SAML Integration 1.5 Keystores-03](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.5%20Keystores-03.png?raw=true)

7. Open **File Explorer** (**My Computer**) and navigate to the folder noted 

The folder should be: 

> C:\Users\<Username>\2K-Toolkit\

![SAML Integration 1.5 Keystores-04](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.5%20Keystores-04.png?raw=true)

### Generated Keystore

Inside the folder, you should see a new JKS file.

File Type | File Name Format | Usage
--- | --- | ---
Java KeyStore | _AppName_-_UniqueID_-Combined-mykeystore.jks | Contains Signing and Encryption Private Keys and Certificates

### Important
**It is important to keep your keystore file in a secure location**.