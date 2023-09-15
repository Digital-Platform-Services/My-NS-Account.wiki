[**`Home`**](https://github.com/Digital-Platform-Services/My-NS-Account/wiki)

My NS Account offers both _non-production_ and _production_ environments. We **strongly recommend** integrating your non-production application(s) into our _non-production_ environment. Once successfully integrated, simply repeat these processes for a production integration.

## Request Signing/Encryption Certificates

1. Download and complete a copy of our [My NS Account Certificate Signing Request Form](https://github.com/Digital-Platform-Services/My-NS-Account/wiki/Completing-a-Certificate-Signing-Request-Form)

2. [Generate CSR and Private Keys for Signing and Encryption Certificates](https://github.com/Digital-Platform-Services/My-NS-Account/wiki/Generate-CSRs-and-Private-Keys-for-Signing-and-Encryption-Certificates)

3. Return both CSR files and the completed Certificate Signing Request Form to [NSIdentity@novascotia.ca](mailto:nsidentity@novascotia.ca)

Certificates are typically turned around within 2 business days.

Certificates generated for _non-production_ integrations are not acceptable for use with _production_ integrations. Please request a separate set of cryptographic documents for production integrations.

## Metadata 

1. Download the [My NS Account RFC Forms.xlsm](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-System/raw/master/Forms/NSiD%20-%20RFC%20Forms.xlsx) document and follow the “[Completing an RP Connectivity Form](https://github.com/Digital-Platform-Services/My-NS-Account/wiki/Completing-an-RP-Connectivity-Form)” instructions

2. Create an RP metadata file that includes the end-points of your application. Choose either: [SAML metadata template](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-System/blob/master/Metadata%20Template/Metadata%20Template.xml) or view our [OIDC templates](https://github.com/Digital-Platform-Services/My-NS-Account/wiki/Example-OIDC-Metadata)

3. Send the metadata file and completed My NS Account RFC Form to: NSIdentity@NovaScotia.ca

Once your application metadata has been received, an My NS Account integration advisor will provide the *IdP Metadata* file your application will need to facilitate secure communicate with My NS Account 

The metadata integration process is usually completed within 3 business days. Once integrated, you will be notified, asked to test the integration and provide confirmation

### Production integrations

Prior to launching your production service, complete the [Login Support Helpdesk Form](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-System/raw/master/Forms/NSiD%20-%20Login%20Support%20Help%20Desk%20Forms_APPNAME.xlsx) and send to: NSIdentity@NovaScotia.ca. 

See [Completing the Helpdesk Form](https://github.com/Digital-Platform-Services/My-NS-Account/wiki/Completing-the-Helpdesk-Form) for more information.