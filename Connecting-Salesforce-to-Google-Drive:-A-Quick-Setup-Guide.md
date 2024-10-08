# Getting Started

Google Cloud Services play a crucial role in modern enterprise applications, and this is especially true for Salesforce. Eventually, the file storage in Salesforce may become exhausted, prompting the need to migrate files to a cloud-based storage solution. This is where Google Drive comes in handy.

There are several ways to configure the integration with Google Drive. You can use out-of-the-box [Google Apps](https://help.salesforce.com/s/articleView?id=experience.google_apps_about.htm&type=5) to establish communication, or set up [OAuth](https://developers.google.com/identity/protocols/oauth2) authorization, enabling Salesforce users to access Google Drive. Another approach is to integrate the entire Salesforce Environment with Google Drive, treating it as a unified system rather than handling users individually. This type of integration is achieved through the use of a [Service Account](https://cloud.google.com/iam/docs/service-account-overview).

The choice of integration depends on your specific needs. The Apex Google Drive Library can function in any setup as long as it has a valid access token. However, a common scenario is configuring the integration to treat the entire Salesforce Environment as a single entity with access to Google Drive. Let's focus on this option as a starting point.

## Service Account

A Service Account is a special type of account that is not created for personal use, but for the entire application (or Salesforce Environment). Your Salesforce Environment uses these Service Accounts to make authorized API calls to Google Drive when performing specific actions, such as uploading, searching, sharing files, etc. In this setup, there is one Google Drive instance responsible for the entire environment, and this type of integration treats the environment as a whole, without considering individual users separately. Please refer to [this](https://cloud.google.com/iam/docs/service-account-overview) documentation.

### Google Drive Settings

To begin setting up the integration on the Salesforce side, it is essential to first configure Google Drive. This involves creating a _Project_, activating the _Google Drive API_, creating a _Service Account_, and setting up its _Credentials_.

First, sign in with your personal (or business) account and go to the [Google Cloud Console](https://console.cloud.google.com/). This is where Google Cloud services are configured at the enterprise level, rather than for individual users. You will use this page throughout the integration process.

- The first step is to create a project. You can follow the detailed instructions on this documentation page - [[link]](https://developers.google.com/workspace/guides/create-project)
- The second step is to activate the Google Drive API, as no services are enabled by default for a newly created project. Use this documentation page to activate the Google Drive API for your project - [[link]](https://support.google.com/googleapi/answer/6158841?hl=en)
- The last step is to create a Service Account and receive a key. You can retrieve a key in either .JSON or .P12 format. See below to determine what type of key you need. Refer to this documentation - [[link]](https://support.google.com/a/answer/7378726?hl=en). Please note that some steps may overlap with what you’ve already completed and can be skipped accordingly.

The choice of key depends on your integration needs, whether you need additional information, whether you want to use Google Drive for other applications, etc. Use the block diagram below to select the type of key that is right for you. Once you've figured that out, the next steps involve only the Salesforce setup.
<p align="center"><img src="https://github.com/user-attachments/assets/523febf9-500e-4835-ae86-d5ab7cde3cb0"/></p>

### Salesforce Settings

Once you have the key, whether it's in .JSON or .P12 format, you'll need to use it to obtain an access token. This is because the key is merely an authorization method and does not, on its own, grant access to Google Drive. You can use whichever approach works best for you and skip this section entirely. However, we provide recommended (and not really) approaches for doing this.

**Named Credentials & External Credentials**

The recommended approach for this type of task is to use Named Credentials and External Credentials, along with a generated Certificate. This method is more secure for your key and allows for better code structure since you don't have to manage it manually in Apex. The sequence of actions for this approach includes:

1. Creating the JKS certificate from the received key.
2. Upload the certificate to Salesforce.
3. Creating External Credentials from a certificate.
4. Creating Named Credentials from External Credentials.
5. Use Named Credentials in Apex to obtain an access token.

**Manually with Apex**

On the other hand, if using out-of-the-box tools is not suitable for you for any reason, you can generate an access token using only Apex. To do this, you need to store the JSON key in a way that allows you to access all its data in Apex. For the sake of demonstration, this data will be represented as hard-coded variables (please don't do that).

    private String PRIVATE_KEY = '-----BEGIN PRIVATE KEY-----\nMIIAvCIBA...'; 
    private String SERVICE_ACCOUNT_EMAIL = 'test-110@vital-lyceum-416627-h9....';

    private String generateJwtToken() {
        Long issuedAt = DateTime.now().getTime() / 1000;
        Long expiresAt = issuedAt + 3600; // Token valid for 1 hour
        
        Map<String, Object> header = new Map<String, Object>();
        header.put('alg', 'RS256');
        header.put('typ', 'JWT');
        
        Map<String, Object> claim = new Map<String, Object>();
        claim.put('iss', SERVICE_ACCOUNT_EMAIL);
        claim.put('scope', 'https://www.googleapis.com/auth/drive');
        claim.put('aud', 'https://oauth2.googleapis.com/token');
        claim.put('exp', expiresAt);
        claim.put('iat', issuedAt);
        
        String headerEncoded = EncodingUtil.base64Encode(Blob.valueOf(JSON.serialize(header))).replace('+', '-').replace('/', '_').replace('=', '');
        String claimEncoded = EncodingUtil.base64Encode(Blob.valueOf(JSON.serialize(claim))).replace('+', '-').replace('/', '_').replace('=', '');
        
        String signatureInput = headerEncoded + '.' + claimEncoded;
        Blob signature = Crypto.sign('RSA-SHA256', Blob.valueOf(signatureInput), EncodingUtil.base64Decode(cleanPrivateKey(PRIVATE_KEY)));
        String signatureEncoded = EncodingUtil.base64Encode(signature).replace('+', '-').replace('/', '_').replace('=', '');
        
        String createdJwtToken = headerEncoded + '.' + claimEncoded + '.' + signatureEncoded;
        return createdJwtToken;
    }

    private String generateAccessToken(String jwtToken) {
        HttpRequest req = new HttpRequest();
        req.setEndpoint('https://oauth2.googleapis.com/token');
        req.setMethod('POST');
        req.setHeader('Content-Type', 'application/x-www-form-urlencoded');
        req.setBody('grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer&assertion=' + jwtToken);
        
        Http http = new Http();
        HttpResponse res = http.send(req);
        Map<String, Object> responseMap = (Map<String, Object>) JSON.deserializeUntyped(res.getBody());
        String accessToken = (String) responseMap.get('access_token');
        return accessToken;
    }

    private String cleanPrivateKey(String privateKey) {
        privateKey = privateKey.replace('-----BEGIN PRIVATE KEY-----', '');
        privateKey = privateKey.replace('-----END PRIVATE KEY-----', '');
        privateKey = privateKey.replace('\n', '').replace('\r', '');
        return privateKey;
    }

In the example provided above, test credentials from the Service Account are used (you will have your own credentials). Pay special attention to the `cleanPrivateKey` method, which removes unnecessary symbols and markings from the private key you received. This step is crucial, as failing to do so may result in an authorization error from the Google Drive API.

## What Does the Library Do?

All elements of the integration are configured, and we are already generating an access token. The main question is: **why isn't this much-touted library helping us in any way?**

- First, we aimed to eliminate any concerns about the security of your data and to organize everything so that the library operates only when the entire integration process is complete. 
- Second, this non-interference allows the library to function independently of specific environment settings, making deployment easier. Using this library is so straightforward that you can simply take the folder, place it in your  repository, and deploy it. That’s it! The entire functionality of the library is at your fingertips, no manual steps, settings, or anything else required.

### How Do You Begin Using This Library?

The starting point of the library is the `GoogleDrive` class, which encapsulates all actions related to Google Drive. Creating an instance of this class is the primary task. Its constructor is defined as follows:

     public GoogleDrive(GoogleCredential credentials, String applicationName) {
        this.credentials = credentials;
        this.userAgentName = applicationName;

        this.driveStream = new DriveList(this);
        this.fileStream = new FileList(this);
    }

As you can see, it requires an instance of the `GoogleCredential` class and a `String` value. The `GoogleCredential` class contains only your access token and its type — no other data. The `applicationName` parameter is used solely to identify the entity performing specific operations with the Google Drive API. While it can be useful for logging and diagnostics, it does not impose any mandatory requirements.

Assuming you have already generated an access token, creating all the necessary instances will look like this:

        GoogleCredential yourCreds = new GoogleCredential();
        yourCreds.accessToken = yourAccessToken;
        yourCreds.tokenType = 'Bearer';

        GoogleDrive driveService = new GoogleDrive(yourCreds, 'Apex/1.0 (Salesforce Library)');
    
Once you’ve set up the integration, created an access token, and instantiated the `GoogleDrive` class — your gateway to using the Salesforce Google Drive Library, nothing else stands in your way. From this point on, you have full access to the capabilities for working with files in Google Drive.

### <span id="library-assist">Can the Library Assist with Integration?</span>

Yes, it can. Despite the above-mentioned point that the library does not interfere with the integration process, there is one procedure in which it can be useful: the organization of your code.

The Apex Google Drive Library provides you with the `GoogleAuthorizer` interface, which you can implement in your custom class. This interface requires you to implement the `retrieveAccessToken` method, in which you must include the code to obtain the access token. The specific code is entirely up to you.

    public with sharing class CustomGoogleAuthorizer implements GoogleAuthorizer {
        // Interface Method
        public String retrieveAccessToken() {
            // Your Code...
            return obtainedAccessToken;
        }
    }

Once you've created a custom class that implements the interface, the library provides a `GoogleAuthorizationCodeFlow` builder to generate the `GoogleCredential` for you. All you need to do is specify the name of your custom class, and it will be executed automatically. The access token returned by the class will be used.

    GoogleCredential googleDriveCredentials = new GoogleAuthorizationCodeFlow.Builder()
        .setLocalGoogleAuthorizer('CustomGoogleAuthorizer')
        .build();

    GoogleDrive googleDriveLibrary = new GoogleDrive(googleDriveCredentials, 'Apex/1.0 (Salesforce Library)');
    ...

This approach achieves the same result as if you were creating it manually. However, the code is presented in a more structured format, allowing for better navigation and management. This method is still the recommended practice.