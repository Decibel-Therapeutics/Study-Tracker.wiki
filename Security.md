This document describes configuration for the various layers of authentication, authorization, and general security best-practices.

## Contents

- [Single Sign-On](#single-sign-on)
    - [Okta SAML 2](#okta-saml-20)
- [Transport Level Security](#transport-level-security)

## Single Sign-On

### Okta SAML 2.0

##### Important Note

This is currently a development feature, expected to be released in version 0.4.0. It works, but 
with a few caveats:

- Keystore files must be packaged with the application on the classpath. This means you must build 
  the application from source, with your `.jks` and `.p12` files in the `src/main/resources` 
  directory, and not use one of the provided release `.war` files.
- Users authenticating with Okta must already be registered in the Study Tracker database. Okta must 
  return a matching email or username during the SAML handshake to identify the user to the Study 
  Tracker application.
- Though it is generally recommended for production deployment, [enabling transport layer security (TLS)](#enabling-ssl) 
  for your app may be required to allow Okta to authenticate users.

1. Configure your application in the Okta portal. Be sure that you use SAML 2 and not OAuth. Using 
   your Study Tracker host as a root URL, configure the Okta app to use the following endpoints for 
   your Study Tracker instance:

    - Single Sign-On URL: `/saml/SSO`
    - Audience URI (SP Entity ID): `/saml/metadata`
    
    So for example, if your Study Tracker app was being hosted at `https://mystudytracker:8443`, the 
   SSO URL value would be `https://mystudytracker:8443/saml/SSO`. *These URLs are case-sensitive*. 
   
2. Add the following items to your `application.properties` file:
   
    ```
    security.sso=okta-saml
    saml.audience=http://localhost:8080/saml/metadata
    saml.idp=xxxxx
    saml.metadata-url=xxxx
    ```    

    The `saml.idp` and `saml.metadata-url` values refer to the Identity Provider Issuer and Identity 
    Provider metadata URL values in the Okta app configuration, respectively. The `saml.audience` 
    value should configured as your application's host, with `/saml/metadata` appended to it.

3. Generate a JKS keystore and save it on the application classpath. For example:
  
    ```bash
    keytool -genkeypair -alias stsaml -keypass mypassword -keystore saml-keystore.jks
    ```
  
    Add the keystore location, alias, and password to your `application.properties` file:

    ```
    saml.keystore.location=classpath:saml-keystore.jks
    saml.keystore.alias=stsaml
    saml.keystore.password=mypassword
    ```


## Transport Level Security

### Enabling SSL

1. Generate a PKCS12 keystore for handling encryption keys and save it to the application classpath.
   For example, to generate a keystore and self-signed certificate:

    ```bash
    keytool -genkeypair -alias stsslstore -keyalg RSA -keysize 2048 -storetype PKCS12 -keystore stssl.p12 -validity 3650
    ```
   
2. Configure Study Tracker to use SSL and your created keystore by adding the following attributes 
   to your `application.properties` file:
   
    ```
    server.port=8443  # use 443 for production
    server.ssl.enabled=true
    server.ssl.key-store-type=PKCS12
    server.ssl.key-alias=stsslstore
    server.ssl.key-store=classpath:stssl.p12
    server.ssl.key-store-password=xxxxx
    ```