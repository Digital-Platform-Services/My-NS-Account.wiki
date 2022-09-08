[**`Home`**](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki)

### EntityDescriptor

**`ID`** - This globally unique identifier (GUID) must be a unique value, which cannot start with a number. Adding an underscore character to the beginning will ensure the metadata passes validation. GUIDs can be generated using an online tool, such as: https://www.guidgenerator.com/online-guid-generator.aspx

**`entityID`** - each metadata must contain a unique _entityID_. It is recommended to include terms that name your app and environment. For example: _ca.yourAppName.dev_ - including protocols  such as "https" etc. are not required.

**`validUntil`** - the metadata must contain a _validUntil_ expiry date. It is recommend to align the metadata expiry date to the expiry date of the certificates used to sign and encrypt (this will simplify renewal of certificates and metadata, as both will expire at the same time).

Example

```xml
<md:EntityDescriptor 
xmlns:md="urn:oasis:names:tc:SAML:2.0:metadata" 
xmlns:ds="http://www.w3.org/2000/09/xmldsig#" 
xmlns:mdui="urn:oasis:names:tc:SAML:metadata:ui" 
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
ID="_6AF78AE6EB32451BBE2B7F9E9613346E" 
entityID="ca.yourAppName.dev"
validUntil="yyyy-mm-ddT00:00:00.000Z">
```

### Display Name and Description

Include the unique application name and a brief, one-line description of the application, for both English and French. For all non-production (dev/test/stage) application integrations, we recommend including the application environment, in brackets. 

For example: 
```xml
<mdui:DisplayName xml:lang="en">Application name (DEV)</mdui:DisplayName>
<mdui:DisplayName xml:lang="fr">Nom de l'application (DEV)</mdui:DisplayName>
```
```xml
<mdui:Description xml:lang="en">Description of your application (DEV)</mdui:Description>
<mdui:Description xml:lang="fr">Description de votre candidature (DEV)</mdui:Description>
```
The application name and description will be displayed to NSLS account holders when managing their accounts.

### Services

These services must be included in the metadata:

**`ChangeNotifyService`** (change notification)
+ Handled at the _ChangeNotifyService_ URL in the metadata file
+ Informs your application if the user has changed their user information (username, name, email, etc.) in the NSLS
+ Your application is not required to support this service, but it must be included in your metadata file

**`SingleLogoutService`** (sign-out)
+ Handled at the _SingleLogoutService_ URL in the metadata file
+ Allows the user to logout of the service
+ Incites a federated logout which logs the user out of all authenticated applications
+ We do not require your application to log out on a federated logout that you do not initiate but do require you to return a message to the NSLS noting successful completion
+ Presently there are two Single Logout Bindings supported: `SOAP` and `HTTP-Redirect`. Choose one binding for _SingleLogoutService_ and remove the other from the file, before signing.

**`ManageNameIDService`** (user revocation notification)
+ Handled at the _ManageNameIDService_ URL in the metadata
+ Informs your application if the user chooses to revoke their access to your application in the NSLS
+ Your application is not required to support this service, but it must be included in your metadata file. 
+ The _ManageNameIDFormat_ format must be "persistent": 

```xml
<md:NameIDFormat>urn:oasis:names:tc:SAML:2.0:nameid-format:persistent</md:NameIDFormat> 
```

**`AssertionConsumerService`** (sign-in)
+ Handled at the _AssertionConsumerService_ URL in the metadata file
+ Allows the user to authenticate to a service
+ Leverages single sign on if the user has already authenticated

### Certificates

+ Ensure your metadata includes both signing and encryption certificates
+ Ensure your signing and encryption certs match the correct parameter

```xml
<md:KeyDescriptor use="signing"> /* contains the signing certificate */
<md:KeyDescriptor use="encryption"> /* contains the encryption certificate */
```

### General Recommendations

+ Encoding - ensure metadata files are saved in UTF-8 encoding, prior to attempting to sign and validate the metadata file using the Metadata Toolkit
+ Secure service endpoint URLs - ensure your service endpoint URLs are using secure protocol 'https' (communicating over port 443)
+ Ensure you're using the latest versions of the [2Keys Toolkit](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/tree/master/Metadata%20Toolkit) and [SAML metadata template](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/tree/master/Metadata%20Template)
