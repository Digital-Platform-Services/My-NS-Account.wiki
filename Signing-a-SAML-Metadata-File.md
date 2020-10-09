[`Home`](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki)

### What's in a signature

Digitally signing your metadata XML file allows our Identity Provider to verify the authenticity of your metadata file (i.e. no one tampered with it) while providing non-repudiation that you are the issuer of this metadata file.

## Signing your metadata file

Start by opening the NS Metadata Toolkit. [Learn more](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki/1.2-SAML-Integration-%E2%80%93-Loading-NS-Metadata-Toolkit)

From the Toolkit, select the **Metadata Validation** tab.

![SAML Integration 1.7 Signing a metadata file-01](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.7%20Signing%20a%20Metadata%20File-01.png?raw=true)

### Metadata Details

1. In the **File** tab, select _Browse_ from the **File** text field, to locate your unsigned metadata file

2. **Entity Type** - choose **SP** as the entity type, from the drop-down list. SP in this case stands for Service Provider and is analogous to Relying Party. Your application is a service provider to your users and a relying party to the NSLS.

3. **CATS Specification** - choose **CATS 2.0** from the drop-down list. 
  The CATS Specification standard to which the NSLS adheres presently is the Cyber Authentication Technology Solutions 2.0: SAML 2.0 Deployment Profile Final r8.2
https://canada-ca.github.io/CATS-STAE/archive/CATS_V2_0_Deployment_Profile_Final_r8_2_en.pdf

4. **Validation Type** - ensure the blue button is set to **_Validate and Sign_**. The Validate and Sign option will (1) set the Toolkit to complete a cursory verification of compliance with the CATS and XML standards and (2) sign the metadata file.

![SAML Integration 1.7 Signing a metadata file-01a](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.7%20Signing%20a%20Metadata%20File-01-a.png?raw=true)

### Key Store

1. From the **File** text field, select _Browse_ and locate your Key Store file 

2. In the **Password** text field, enter the password to your Key Store file 

3. In the **Signing Alias** text field, enter the Key Store signing alias in this field. The signing alias tells the NS Metadata Toolkit which key to use to sign the metadata file (signing vs. encryption). 

![SAML Integration 1.7 Signing a metadata file-01b](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.7%20Signing%20a%20Metadata%20File-01-b.png?raw=true)

### Locating your Signing Alias

<!--
There are 3 ways to locate your signing alias. 

**Method 1 - Signing PEM file name** 

The signing alias is the first segment before the _-sign.pem_ of the signing PEM file used in your Java Key Store. For example, if **TestApp-Dev-112233445566-sign.pem** was your signing PEM file, the signing alias would be **TestApp-Dev-112233445566**

-->

**Java Keytool Application**

You can use the Java Keytool application located in Java 32 bit installations:

>C:\Program Files (x86)\Java\<java version>\bin\keytool.exe

>**i.e.** C:\Program Files (x86)\Java\jre1.8.0_231\bin\keytool.exe

Or, for 64 bit installations:

>C:\Program Files\Java\<java version>\bin\keytool.exe

>**i.e.** C:\Program Files\Java\jre1.8.0_231\bin\keytool.exe

From a command prompt/terminal window run the following command: 

` keytool -list -v -keystore your-keystore-file.jks `

You should see an output like this: 

```
Keystore type: jks 
Keystore provider: SUN
```

Your keystore should contain at least 2 entries;

```
Alias name: YOURAPP12345678
Creation date: 13-Nov-2019
Entry type: PrivateKeyEntry
Certificate chain length: 1
Certificate[1]:
Owner: C=CA, O=Province of Nova Scotia, OU=ICAM, CN=YOURAPP12345678
Issuer: C=CA, O=Province of Nova Scotia, OU=ICAM, CN=TE-ICAMSubCA1

Alias name: YOURAPP12345678-enc-e
Creation date: 13-Nov-2019
Entry type: PrivateKeyEntry
Certificate chain length: 1
Certificate[1]:
Owner: C=CA, O=Province of Nova Scotia, OU=ICAM, CN=YOURAPP12345678-enc-e
Issuer: C=CA, O=Province of Nova Scotia, OU=ICAM, CN=TE-ICAMSubCA1
```

In this example, the signing alias is the Alias name value that **does NOT** include the **-enc** _or_ **-e** suffix.

>

<!--
**Method 3 - Viewing an encoded Key Store using a text editor**

You can view the encoded contents of your Java Key Store using a text editor (i.e. Notepad) and see the signing alias.

In the following image, you can see the signing alias appears as plain text and should have a name similar to those PEM file certificates that were loaded into the Java key store. 

The signing alias **does _NOT_** include the -enc or -e suffix.

![SAML Integration 1.7 Signing a metadata file-02](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.7%20Signing%20a%20Metadata%20File-02.png?raw=true)
-->

### Ready to validate

Click the Validate button to sign and validate your metadata file!

You may be prompted for the password for your Private Signing Key. If so, enter the password to continue.

Upon completion of the signing you should see the screen below which allows you to download the newly signed metadata file. 

![SAML Integration 1.7 Signing a metadata file-02](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.7%20Signing%20a%20Metadata%20File-03.png?raw=true)

## Metadata Review

***
Question: When I open signed metadata file with text editor, ```&#13;``` was added to the end of a number of lines. It seems ```&#13;``` represents a carriage return. Will this affect the validity of the metadata?

Answer: As of Java Runtime version **jre1.8.0_241**, the NS Metadata toolkit inserts the ```&#13;``` characters when signing the metadata document. This **will not** cause metadata files to fail validation. 
***

## Next steps

To complete the integration with the NSLS, submit your signed metadata file to Digital Platform Services.

If you are integrating with our test environment, the signed metadata file is the last item needed.

If you are integrating with our production environment, you'll also need to complete a helpdesk form. 