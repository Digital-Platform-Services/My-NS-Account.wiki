[**`Home`**](https://github.com/Digital-Platform-Services/My-NS-Account/wiki)

OpenID Connect 1.0 is a simple identity layer on top of the OAuth 2.0 protocol. It
enables Clients to verify the identity of the End-User based on the authentication
performed by an Authorization Server, as well as to obtain basic profile information
about the End-User in an interoperable and REST-like manner.


OpenID Connect implements authentication as an extension to the OAuth 2.0
authorization process. Use of this extension is requested by Clients by including
the openid scope value in the Authorization Request. Information about the
authentication performed is returned in a JSON Web Token (JWT) called an ID Token.
OAuth 2.0 Authentication Servers implementing OpenID Connect are also referred to
as OpenID Providers (OPs). OAuth 2.0 Clients using OpenID Connect are also referred
to as Relying Parties (RPs).


My NS Account supports both confidential and public clients using the **Authorization Code Flow**. The Implicit and Hybrid Flows are **not** supported, as per [iGov.OAuth2](https://openid.net/specs/openid-igov-oauth2-1_0-02.html#rfc.section.3.1.7) 
and [CATS 3](https://canada-ca.github.io/CATS-STAE/oidc1-en.html)
requirements. latest doc https://openid.net/specs/openid-igov-oauth2-1_0.html

Refer to [OIDC](http://openid.net/specs/openid-connect-core-1_0.html) for complete details of the OpenID Connect protocol.

[**Latest OIDC Specification Doc**](https://github.com/Digital-Platform-Services/My-NS-Account/blob/master/docs/My%20NS%20Account%20OIDC%20Integration%20Guide_v1.4.pdf)

## Confidential Client Authorization Code Flow
Confidential clients must pass the authentication request parameters as a JWT as
defined in [OIDC](http://openid.net/specs/openid-connect-core-1_0.html) section 6. Requests to the Token Endpoint must use a
client_assertion_type of **urn:ietf:params:oauth:client-assertion-type:jwt-bearer** and
include a **signed JWT** for client authentication, as specified in [RFC7523](https://tools.ietf.org/html/rfc7523).

**Note: **
**Confidential Client**
1. RP should host  jwks_uri which includes public key from RP side and this needs to be reachable to IDP.
1. Signing is MUST.
1. Encryption is Optional also only applicable for Auth Request and Not for Token request and needs to be updated on RP metadata.



## Public Client Authorization Code Flow
Public clients must perform **Proof of Key Code Exchange (PKCE)** with an **S256
code challenge**, as specified in [iGov.OAuth2](https://openid.net/specs/openid-igov-oauth2-1_0-02.html#rfc.section.3.1.7).

## Authorization Code Flow Overview

![Authorization Code Flow](https://raw.githubusercontent.com/Digital-Platform-Services/Nova-Scotia-Login-System/master/img/OIDC-Authorization-Code-Flow.png)

