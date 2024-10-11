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

Once you have the key, whether it's in .JSON or .P12 format, you'll need to use it to obtain an access token. This is because the key is merely an authorization method and does not, on its own, grant access to Google Drive. You can use whichever approach works best for you and skip this section entirely. However, I'll provide a guide on the most common and recommended approach for obtaining an access token.

**Salesforce Certificate and JWT Class**

The recommended approach for this type of task is to use the Salesforce Certificate along with the JWT Class. This method is more secure and allows for better code structure since you don't have to manage it manually in Apex. The sequence of actions for this approach includes:

1. Creating the JKS certificate from the received key.
2. Upload the certificate to Salesforce.
3. Using the JWT Class in Apex and Certificate - create a JWT token.
4. Exchange the JWT token for an Access Token.

Let’s take a closer look at each of these steps in detail:

1. Creating the JKS certificate from the received key.

Depending on the type of key you received (JSON or P12), you'll need to run a specific set of commands using [OpenSSL](https://slproweb.com/products/Win32OpenSSL.html) and the [Java Development Kit (JDK)](https://www.oracle.com/ca-en/java/technologies/downloads/). If you don’t have these tools installed, please install them first. Below is the sequence of steps required to create a JKS certificate, which will later be uploaded to Salesforce. If you received a .JSON key, follow all the commands from the beginning. If you received a .P12 key, you only need to execute the command in step 5.

**Step 1**. Extract the private key from the `private_key` value in the JSON file and save it as a separate file with a .PEM extension. Then, format your key correctly by ensuring it has base64 encoding, a header, a footer, and lines split by 64 characters each. This step is crucial because an incorrectly formatted key can block further steps, so double-check that it is correct.

    -----BEGIN PRIVATE KEY-----
    MIIBVwIBADANBgkqhkiG9w0BAQEFAASCATwwggE4AgEAAkE...
    ...base64-encoded content...
    ...more base64-encoded content...
    -----END PRIVATE KEY-----

**Step 2**. Certificate Signing Request (CSR). This step is required to generate a public certificate later. Open your OpenSSL Command Prompt and navigate to the folder containing the private key with the .PEM extension that you created in the previous step. Then, run the following command:

`openssl req -new -key service_account_key.pem -out service_account.csr`

- `service_account_key.pem` is the name of your private key file, and `service_account.csr` is the name of the file you are generating.

During the process, OpenSSL will ask you to enter details such as:

- Country Name (2-letter code): e.g., US
- State or Province Name: e.g., California
- Locality Name (City): e.g., San Francisco
- Organization Name: e.g., Your Company
- Common Name: This is typically your Google service account’s email, like test-110@vital-lyceum-426217-h7.iam.gserviceaccount.com
- Email: This is typically your Google service account’s email, like test-110@vital-lyceum-426217-h7.iam.gserviceaccount.com
- A challenge password: Create a password that is at least 6 characters long

All other fields are optional, and you can skip them by simply pressing Enter.

**Step 3**. Creating a self-signed certificate. Run the following command to generate it:

`openssl x509 -req -days 365 -in service_account.csr -signkey service_account_key.pem -out service_account_cert.crt`

- `service_account_key.pem` is the name of your private key file, `service_account.csr` is the signing request file you created in the previous step, and `service_account_cert.crt` is the file you are generating.

**Step 4**. Convert the private key and certificate using the command below:

`openssl pkcs12 -export -in service_account_cert.crt -inkey service_account_key.pem -out service_account.p12 -name "ServiceAccount"`

- `service_account_key.pem` is the name of your private key file, `service_account_cert.crt` is the self-signed certificate, and `service_account.p12` is the name of the file you are generating.

You will be prompted to create an export password, which will be necessary when uploading the certificate. It is recommended to use the same password you set earlier.

**Step 5**. Once you have the .P12 file, you need to convert it to a .JKS file for uploading to Salesforce. For this conversion, we will not use the OpenSSL, but instead will use [JDK](https://www.oracle.com/cis/java/technologies/downloads/) with the following command in the terminal (you can continue using the OpenSSL Command Prompt):

`keytool -importkeystore -srckeystore service_account.p12 -srcstoretype PKCS12 -destkeystore service_account2.jks -deststoretype JKS`

- `service_account.p12` is the name of your .P12 file and `service_account2.jks` is the name of the file you are creating.

As part of the conversion process, you will need to set and specify a password, which will be needed not only here, but also when uploading this certificate to Salesforce.

2. Upload the certificate to Salesforce.

Log into your Salesforce environment and navigate to Setup. Use the search bar on the left to find "Certificate and Key Management", then open it. In the displayed window, click the "Import from a Keystore" button, and in the next window, upload the JKS Certificate you created in the previous step and provide its password.

This adds the certificate to Salesforce so it can be used for signing the JWT Token. What is signing, you ask? Stay tuned, let’s move forward.

3. Using the JWT Class in Apex and Certificate - create a JWT token.

**Manually with Apex**

On the other hand, if using out-of-the-box tools is not for you for whatever reason, you can just use Apex. This approach **is not** recommended, but it is provided here for general awareness. Please use it (or, better yet, avoid using it) with caution.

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

## What Does the Library Do?

All elements of the integration are configured, and we are already generating an access token. The main question is: **why isn't this much-touted library helping us in any way?**

- First, we aimed to eliminate any concerns about the security of your data and to organize everything so that the library operates only when the entire integration process is complete. 
- Second, this non-interference allows the library to function independently of specific environment settings, making deployment easier. Using this library is so straightforward that you can simply take the folder, place it in your  repository, and deploy it. That’s it! The entire functionality of the library is at your fingertips, no manual steps, settings, or anything else required.

### How Do You Begin Using This Library?

The starting point of the library is the `GoogleDrive` class, which encapsulates all actions related to Google Drive. Creating an instance of this class is the primary task. Its constructor is defined as follows:

     public GoogleDrive(GoogleCredential credentials, String applicationName) {
        ...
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