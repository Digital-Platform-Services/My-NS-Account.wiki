[`Home`](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki)

The Nova Scotia Login Service offers both _non-production_ and _production_ environments.

We **strongly recommend** following these processes to, first, integrate your non-production application(s) into the Nova Scotia Login Service _non-production_ environment. Once successfully integrated, simply repeat these processes for a production system integration.

## Phase 1 – Generate private keys and certificate signing requests
1. Using the [2Keys Client Tools](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki/2Keys-Client-Tools) follow [these instructions](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki/Generating-Private-Keys-and-Certificate-Signing-Requests) to generate both signing and encryption private keys and certificate signing requests (.csr)
2. Next, complete the [NSLS Certificate Signing Request Form](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki/Completing-a-Certificate-Signing-Request-Form)
3. Send both .csr files and the completed NSLS Certificate Signing Request Form to: DigitalPlatformServices@novascotia.ca - **NEVER** send private keys or private key passwords
4. Certificates are usually generated and returned to you within 2 business days

Certificates generated for _non-production_ integrations are not acceptable for use with _production_ integrations. 

## Phase 2 – Metadata 
1.  Generate, then sign your metadata file using the certificates acquired in Phase 1
2. Download the [NSLS RFC Forms.xlsm](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/raw/master/Forms/NSLS%20-%20RFC%20Forms.xlsm) document and follow the “[Completing an RP Connectivity Form](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki/Completing-an-RP-Connectivity-Form)” instructions
3. Send the signed metadata file and completed NSLS RFC Form to: DigitalPlatformServices@novascotia.ca
4. Once your application metadata has been received, an NSLS integration advisor will provide the *IdP Metadata* file your application will need to facilitate secure communicate with the NSLS
5. The metadata integration process is usually completed within 3 business days. Once integrated, you will be notified, asked to test the integration and provide confirmation

### For production integrations
Prior to the launch of your production service, the [Login Support Helpdesk Form](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/raw/master/Forms/NSLS%20-%20Login%20Support%20Help%20Desk%20Forms_APPNAME.XLSX) must be completed and submitted to: DigitalPlatformServices@novascotia.ca. See, [Completing the Helpdesk Form](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki/Completing-the-Helpdesk-Form) for more information.