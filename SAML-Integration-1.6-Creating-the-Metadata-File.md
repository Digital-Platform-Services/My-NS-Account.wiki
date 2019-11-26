What are Metadata Files?

Creating SAML connection is dependent on two different sides exchanging information to verify a User who is going to login. We are considered an SP initiated provider, which means that the SAML connection session starts with our URL, is redirected back to your identity provider (IDP), and then redirected when successful back to our URL where the User will take the training. When the redirect occurs, it carries with it an assertion that contains information (XML data) that will define the User that is being authenticated.
 
In order to accomplish this task, metadata will need to be exchanged on both sides to describe both the service provider (SP) and the identity provider (IdP) and their end points. We will provide metadata, which will define how our service is configured and how best to communicate with it. It will be used to configure your application to securely exchange data with our IdP. You also provide us with XML data about your application that will define your application and how best to communicate with it for the SAML connection.

Some applications are capable of producing their own metadata files while others rely on you building your own custom file from scratch. We have a template ready for those in the later example. 

## Having your application create a metadata file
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

i.	Signing and Encryption use must be supplied 
ii.	If you have a dual purpose certificate you can use one “undefined” KeyDescriptor or use the certificate in both Signing and Encryption sections.
e.	The following protocols and bindings shall be included: 
i.	SingleLogoutService
The following bindings are supported: 
HTTP-Redirect
SOAP
ii.	ManageNameIDService
 	The following bindings are supported: 
		SOAP
iii.	AssertionConsumerService
The following bindings are supported: 
	HTTP-POST
iv.	Extensions > ChangeNotifyService
The following bindings are supported: 
SOAP
