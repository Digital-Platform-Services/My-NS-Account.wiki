[**`Home`**](https://github.com/Digital-Platform-Services/My-NS-Account/wiki)

My NS Account offers both _non-production_ and _production_ environments.

We **strongly recommend** following these processes to, first, integrate your non-production application(s) into _non-production_ environment. Once successfully integrated, simply repeat these processes for a production integration.

## Private keys and certificate signing requests

1. Generate both signing and encryption private keys and certificate signing request (.csr) files by following [these instructions](https://github.com/Digital-Platform-Services/My-NS-Account/wiki/Generating-Private-Keys-and-Certificate-Signing-Requests)
2. Next, complete the [My NS Account Certificate Signing Request Form](https://github.com/Digital-Platform-Services/My-NS-Account/wiki/Completing-a-Certificate-Signing-Request-Form)
3. Send both .csr files and the completed My NS Account Certificate Signing Request Form to: NSIdentity@NovaScotia.ca - **NEVER** send private keys or private key passwords
4. Certificates are usually generated and returned to you within 2 business days

Certificates generated for _non-production_ integrations are not acceptable for use with _production_ integrations. 

## Metadata 

1. For SAML integrations, use our SAML metadata template to create a (a [metadata XML file](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-System/blob/master/Metadata%20Template/Metadata%20Template.xml)). For OIDC integrations, example templates listing required parameters can be found [here](https://github.com/Digital-Platform-Services/My-NS-Account/wiki/Example-OIDC-Metadata)
2. Download the [My NS Account RFC Forms.xlsm](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-System/raw/master/Forms/NSiD%20-%20RFC%20Forms.xlsx) document and follow the “[Completing an RP Connectivity Form](https://github.com/Digital-Platform-Services/My-NS-Account/wiki/Completing-an-RP-Connectivity-Form)” instructions
3. Send the metadata file and completed My NS Account RFC Form to: NSIdentity@NovaScotia.ca
4. Once your application metadata has been received, an My NS Account integration advisor will provide the *IdP Metadata* file your application will need to facilitate secure communicate with My NS Account 
5. The metadata integration process is usually completed within 3 business days. Once integrated, you will be notified, asked to test the integration and provide confirmation

If your application requires one, create either a  [JKS](https://github.com/Digital-Platform-Services/My-NS-Account/wiki/Creating-a-Keystore-(JKS)) or [PKCS12](https://github.com/Digital-Platform-Services/My-NS-Account/wiki/Creating-a-Keystore-(PKCS12)) using your private keys, private key passwords and certificates.

### Production integrations

Prior to launching your production service, complete the [Login Support Helpdesk Form](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-System/raw/master/Forms/NSiD%20-%20Login%20Support%20Help%20Desk%20Forms_APPNAME.xlsx) and send to: NSIdentity@NovaScotia.ca. 

See [Completing the Helpdesk Form](https://github.com/Digital-Platform-Services/My-NS-Account/wiki/Completing-the-Helpdesk-Form) for more information.