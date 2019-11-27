What are Metadata Files?

In order for Single Sign-on to work it requires the agreement of two parties to allow their servers to pass information between one another. 
This agreement takes the form of a metadata file exchange whereby the **identity provider** (**IdP**) defines how a party that wishes to access user identity information may communicate it. 
In exchange the party that wishes to consume the user identity (_your application_, also known as a **relying party** (**RP**)) also provides communication details explaining how the IdP may return the requested information to it. 

Creating a SAML connection is dependent on two different sides exchanging information to verify a User who is going to login. 

In order to accomplish this task, metadata will need to be exchanged on both sides to describe both the RP and the IdP and their end points. 
We will provide you with the IdP metadata, which will define how our service is configured and how best to communicate with it. It will be used to configure your application to securely exchange data with our IdP. 
You also provide us with XML data about your application that will define your application and how best to communicate with it for the SAML connection.

Some applications are capable of producing their own metadata files while others rely on you building your own custom file from scratch. We have a template ready for those in the later example. 





### Having your application create a metadata file
There are many applications/frameworks/modules that have the ability to allow SAML integration and automatically create a metadata file.

## Creating a custom metadata file
### Minimum metadata requirements
No matter how you go about generating your metadata file, there are a few minimum requirements:
1. A unique EntityID

2. The DisplayName needs to be included in Extensions > UIInfo > DisplayName

3. The Signature shall use:
   + xml-enc-c14n canonicalization
   + rsa-sha256 signature method
   + the following transforms: `enveloped signature` AND  `xml-enc-c14n`
   + sha256 digest method

4. In the SPSSODescriptor:
   + AuthnRequestsSigned must be true

   + WantAssertionsSigned must be true

   + NameIDFormat must be persistent

   + KeyDescriptors 
        + Signing and Encryption use must be supplied 
        + If you have a dual-purpose certificate you can use one “undefined” KeyDescriptor or use the certificate in both Signing and Encryption sections.

   + The following protocols and bindings shall be included: 

Protocol | Binding
--- | ---
SingleLogoutService | _HTTP-Redirect_ and _SOAP_
ManageNameIDService | SOAP
AssertionConsumerService | HTTP-POST
Extensions > ChangeNotifyService | SOAP

## Next steps
Signing your metadata file.
