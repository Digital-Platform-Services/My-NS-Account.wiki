[`Home`](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki)

Now that you've signed and validiated your metadata file, you'll need to complete and submit an RP Connectivity form.

1. Open the [NSLS RFC Forms.xlsm](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/raw/master/Forms/NSLS%20-%20RFC%20Forms.xlsm) in Excel. You may encounter the following message (to continue, click **Enable Editing**). 

![SAML Integration - Submitting your Metadata](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.3%20Loading%20NS%20Metadata%20Toolkit-04.png?raw=true)
 
+ As this Excel workbook contains macros, you will need to click **Enable Content** to allow macros to run.

![SAML Integration - Submitting your Metadata](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.3%20Loading%20NS%20Metadata%20Toolkit-05.png?raw=true)

2. From the **Select Form Type** drop-down, select **RP Connectivity Form (CON)**.

3. From the **Select Environment** drop-down, select **TEST** 

4. Add the name of _your_ application to the **Application Name** field.

![SAML Integration - Submitting your Metadata](https://raw.githubusercontent.com/Digital-Platform-Services/Nova-Scotia-Login-Service/master/SAML%20Integration%20Images/SAML%20Integration%201.8%20RP%20Connectivity-01.png)

+ Once completed, click **Create Form** to generate the form. This should bring you to the Connectivity Workbook in a worksheet named **CON-[Env]-[AppName]**.

5. Complete the RP Connectivity Workbook, using the inline help to assist you. Ensure to include your application details and contact information. 

![SAML Integration - Submitting your Metadata](https://raw.githubusercontent.com/Digital-Platform-Services/Nova-Scotia-Login-Service/master/SAML%20Integration%20Images/SAML%20Integration%201.8%20RP%20Connectivity-02.png)

6. **Save** and **close** the Workbook.

## Next steps
 
Send the signed Metadata file and the completed RP Connectivity Form to Digital Platform Services: DigitalPlatformServices@NovaScotia.ca

The DPS team will inform you when your metadata file has been successfully loaded into the Nova Scotia Login System and will supply you with the NSLS (IdP) metadata file for use in your application.

If you're planning to integrate with our production environment, you'll need to complete our help desk form: 

[Completing the Helpdesk Form](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki/1.9-SAML-Integration-%E2%80%93-Completing-the-Helpdesk-Form).
