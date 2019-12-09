### What's in a signature

Digitally signing your metadata XML file allows our Identity Provider to verify the authenticity of your metadata file (i.e. no one tampered with it) while providing non-repudiation that you are the issuer of this metadata file.

## Signing your metadata file

Start by opening the NS Metadata Toolkit. [Learn more](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/wiki/SAML-Integration-1.2-Loading-NS-Metadata-Toolkit)

Select the **Metadata Validation** section:

![SAML Integration 1.7 Signing a metadata file-01](https://github.com/Digital-Platform-Services/Nova-Scotia-Login-Service/blob/master/SAML%20Integration%20Images/SAML%20Integration%201.7%20Signing%20a%20Metadata%20File-01.png?raw=true)

In the **Metadata Details** section, in the **File** area, select **Browse** and locate your unsigned metadata file.

Leave the **Entity Type** as **SP**, the CATS Specification as **CATS 2.0** and the Validation Type set to **Validate and Sign**

1. SP in this case stands for Service Provider and is analogous to Relying Party. Your application is a service provider to your users and a relying party to the NSLS. 

2. The CATS Specification standard to which the NSLS adheres presently is the Cyber Authentication Technology Solutions 2.0: SAML 2.0 Deployment Profile Final r8.2
https://canada-ca.github.io/CATS-STAE/archive/CATS_V2_0_Deployment_Profile_Final_r8_2_en.pdf

3. Validate and Sign will do some cursory verification of compliance with the CATS and XML standards and Sign the metadata file.
