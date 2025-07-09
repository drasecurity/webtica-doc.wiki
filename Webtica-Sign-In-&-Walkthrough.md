# Webtica Sign In & Walkthrough

## Step 1: Sign In

Go to the Webtica and login and enter the login credentials to proceed

![image](https://github.com/user-attachments/assets/93db5694-6981-4ac3-8a4f-c3b54a275ccd)

![image](https://github.com/user-attachments/assets/a63934d7-8ba3-4f1c-834c-6336cd7155e0)

## Step 2: Dashboard

Once Sign In, the Dashboard page will be launched. Here you can find a list of test cases stored.

![image](https://github.com/user-attachments/assets/3b189239-f38e-40f8-a3f6-0604f36ecdd8)

## Step 3: Test Case

The "Test Case" allows new case to be built.

![image](https://github.com/user-attachments/assets/a883ee4d-dfd6-4dba-a3bb-8516db2ef2ff)


## Step 4: New Test Case

Test case setup: to create new test case, click new test case.

![image](https://github.com/user-attachments/assets/fe413b04-d07b-4484-a8e6-ad63b56c1735)

## Step 5: New Test Case via HAR

Create new test case, you can manually input the steps or directly import from HAR file. To create HAR file, please follow the guideline in [Set up mitmproxy](https://github.com/drasecurity/webtica-doc/wiki/Set-up-mitmproxy-(included-mitmdump)) to record a HAR file. 

![image](https://github.com/user-attachments/assets/ebd0301d-6388-44d2-b83a-53fec6cc9a0b)

## Step 6: Import HAR

Click "Import from HAR file" and select the relevant HAR file from the local computer.

![image](https://github.com/user-attachments/assets/37e0bd1f-843b-4d7b-b0e0-6e4304f0b66a)

## Step 7: Preview HAR

Webtica will show preview of the content of HAR file. You can select and deselect URL to be put in the test case.

![image](https://github.com/user-attachments/assets/07607365-549b-43b1-8489-ea4840c67a02)

## Step 8: Overview of Imported HAR

Preview of the HAR file. After importing from HAR file, you can preview and change the respective parameters for running. The list of URL will be shown in the chronological order as from the HAR file.

![image](https://github.com/user-attachments/assets/66d58a49-d471-46d3-b7a5-ef664d4d6902)

The right pane will show the request headers, request body to be issued for the selected URL request.

![image](https://github.com/user-attachments/assets/0b866d50-7108-48de-9652-d3fb94b169d0)

 All the details can be changed now or later while the changes will be committed by pressing "Save" button.

![image](https://github.com/user-attachments/assets/689ed52b-6a9b-4e3d-aecf-b81a16a3e2ca)

![image](https://github.com/user-attachments/assets/116814e9-420e-40aa-be0c-f4406dc883d7)

### Assertion

In Webtica, assertions can be made to the response of the request, including path, status code, response header and so on. This allows test to be run against any unexpected value of the asserted fields.

![image](https://github.com/user-attachments/assets/166dd501-94ab-4214-82c2-6def31ecda01)

Different comparison operators are available to check against the assertion fields and values.

![image](https://github.com/user-attachments/assets/2ac8a4f7-02ba-4ff9-ac6f-b02673a5156e)

### Security Check

In Webtica, we have a stockpile of standard security check 

![image](https://github.com/user-attachments/assets/7813cbf9-7166-47d5-890c-8e9e824edc2b)

These security checks are built-in to assert a pre-set set of fields to verfiy if the specific URL request in the test case complies with the security check.

![image](https://github.com/user-attachments/assets/bbc71dc3-ecd9-4ba7-a805-5af492e69c5a)

### Logic Controller

In Webtica, we have different logic controller to control the execution flow of the running of the test case.

![image](https://github.com/user-attachments/assets/8636f73b-9a26-4ee9-a1e1-f725f8da747f)

While controller, can be used to run a specific test request a number of times.

![image](https://github.com/user-attachments/assets/abbc84c7-c9cb-474a-b0b3-9c9916628bb7)

Timeout controller, can be used to set limit on how much time to be spent on the specific request before timeout as running failure.

![image](https://github.com/user-attachments/assets/cf66db66-04bc-481c-b70c-d8b3cc69a8a6)

Forward QR code, specific URL request that will be shown with a QR code such as 2-Factor Verification or authentication flow.

![image](https://github.com/user-attachments/assets/b18b051c-4d0c-4fe3-9992-8a793d3545b5)


## Step 9: QR Code 

In same step, as indicated by forward QR code, the QR code scanning page will be shown once the specific test request reached.

![image](https://github.com/user-attachments/assets/356ac0f6-1680-432e-8835-c043e20486f8)

Simply press "Start Auto-Refresh" to reload the QR code.

![image](https://github.com/user-attachments/assets/a11b5eb9-f7c6-4d55-8030-a8b3c585ef4e)

## Step 10: Test Result

Test Result Viewing, in test result, users can observe each test requests with their respective response header and response content.

![image](https://github.com/user-attachments/assets/5503a6f5-43e8-4f6e-ae3f-37417afc1782)

## Step 11: Save/Test/NOW Test

Besides "Save" the HAR file, and "Test" to start trial of a test plan. You can use "NOW" to perform parallel running of the test plan where the result will be shown once finished. The "DELETE" button removes the current test plan.

![image](https://github.com/user-attachments/assets/f8091160-8da6-4e73-8f86-903f0f741bdc)


## Step 12: Generate OpenAPI Doc

To generate OpenAPI Doc, toggle the switch in "Generate OpenAPI Doc"

![image](https://github.com/user-attachments/assets/19a713f6-63c9-45df-8370-ac363f8a1c2b)


## Step 13: Miscellaneous: Settings, Organizations, Account Management

For further management information, please refer to:

[Webtica - Account Management](https://github.com/drasecurity/webtica-doc/wiki/Webtica-%E2%80%90-Account-Management)

[Webtica - Organization](https://github.com/drasecurity/webtica-doc/wiki/Webtica-%E2%80%90-Organization)

[Webtica - Subscriptions & Settings](https://github.com/drasecurity/webtica-doc/wiki/Webtica-%E2%80%90-Subscriptions-&-Settings)





