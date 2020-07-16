[`Home`](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki)

## Phase 1

1. Generate Certificate Signing Request (.CSR) files for signing and encryption. Separate CSRs must be generated for both Test and Production environments.
2. Using the [NSLS Connectivity Forms](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/raw/master/Forms/NSLS%20-%20RFC%20Forms.xlsm), select the form type as "Certificate Signing Request Form (CSR)" from the first tab (Create New Form). 
3. Attach and email the completed form and both .CSR files to: DigitalPlatformServices@novascotia.ca

**Timelines**

* For Test Environment (**TE**): requests submitted by Friday will have certifcates back on Wednesday
* For Production Environment (**PE**): requests submitted by Monday will have certifcates back on Sunday



## Phase 2

Once you receive the certificate, submit the following to DigitalPlatformServices@novascotia.ca

For TE:

* Using the [NSLS Connectivity Forms.xlsm](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/raw/master/Forms/NSLS%20-%20RFC%20Forms.xlsm), select "RP Connectivity Form (CON)" from the *Select Form Type* drop-down on the *Create New Form" tab. *Select Environment*: TEST
* a Metadata file that you created

For PE:

* Using the [NSLS Connectivity Forms.xlsm](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/raw/master/Forms/NSLS%20-%20RFC%20Forms.xlsm), select "RP Connectivity Form (CON)" from the *Select Form Type* 
drop-down on the *Create New Form" tab. *Select Environment*: PROD
* a Metadata file that you created
* Complete and submit the [**Login Support Helpdesk Form**](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/raw/master/Forms/NSLS%20-%20Login%20Support%20Help%20Desk%20Forms_APPNAME.XLSX)

**Timelines**

* TE - documents must be submitted on Friday for deployment on Wednesday
* PE - documents must be submitted on Monday for deployment on Sunday

***
Once your application metadata has been received and integrated, an NSLS specialist will provide the *IdP Metadata* file your application will need to facilitate secure communicate with the NSLS.
***

## Phase 3

Confirm your connectivity by sending an email to DigitalPlatformServices@novascotia.ca