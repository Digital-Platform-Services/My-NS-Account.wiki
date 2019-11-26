Now that you've generated your private keys and CSR files, you'll need to fill out the NSLS Connectivity form.


As part of the integration process, 
complete the NSLS Connectivity Form 
Certificate signing request.

Complete the NSLS Connectivity Form as part of the Certificate signing request.

A CSR is needed when applying for a digital certificate. The CSR is a message sent from an applicant to a certificate authority in order to apply for a digital identity certificate.





1. Open [Nova Scotia RFC Forms.xlsm](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/Nova%20Scotia%20RFC%20Forms.xlsm) in Excel.

You may encounter the following message (to continue, click **Enable Editing**).

![SAML Integration 1.3 Loading NS Metadata Toolkit-04](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.3%20Loading%20NS%20Metadata%20Toolkit-04.png?raw=true)
 
Next, where this Excel workbook contains macros, you will need to click **Enable Content** to allow macros to run.
 
![SAML Integration 1.3 Loading NS Metadata Toolkit-05](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.3%20Loading%20NS%20Metadata%20Toolkit-05.png?raw=true)

2. From the **Select Form Type** drop-down, select **Certificate Signing Request Form (CSR)**.

3. From the **Select Environment** drop-down, select **TEST** 

4. Next, add the name of your application to the **Application Name** field.

![SAML Integration 1.3 Loading NS Metadata Toolkit-06](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.3%20Loading%20NS%20Metadata%20Toolkit-06.png?raw=true)

Once completed, click **Create Form** to generate the form. 

This should bring you to the CSR Workbook in a worksheet named **CSR-[Env]-[AppName]**. Complete this form (ensure to include your application details and contact information).

The Certificate Type will be **One Signing and One Encryption Certificate** unless you have a specific need otherwise. 
 
![SAML Integration 1.3 Loading NS Metadata Toolkit-07](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.3%20Loading%20NS%20Metadata%20Toolkit-07.png?raw=true)

**Save** and **close** the Workbook.

Send the Signing CSR, Encryption CSR and the completed NS Connectivity Form to Digital Platform Services: [DigitalPlatformServices@novascotia.ca](mailto:DigitalPlatformServices@novascotia.ca)

The timeframe for turnaround on generating the Certificates are as follows: 

[**Insert Timeframes Here**]

The Digital Platform Services team will return to you 2 Certificates, one for signing and one for encryption. 

Certificate Type | File Name Format
--- | ---
Signing Certificate | _AppNameUniqueID_-sign.pem
Encryption Certificate | _AppNameUniqueID_-enc.pem

## Next steps

Along with the 2 CSR files you generated, you must send the completed NS Connectivity form to the the Digital Platform Services team, who will use them to produce signed certificates for you.

Additional documentation follows, detailing how to create KeyStores for your application.