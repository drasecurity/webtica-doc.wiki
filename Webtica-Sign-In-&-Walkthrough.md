# Webtica Sign In & Walkthrough

## Step 1: Sign In

Go to the Webtica and login and enter the login credentials to proceed

![image](https://github.com/user-attachments/assets/bee7f033-5f7e-48d4-a2ee-fd8272392d2a)

![image](https://github.com/user-attachments/assets/edd817d7-918e-432d-af4d-d53149efd88e)


## Step 2: Dashboard

Once Sign In, the Dashboard page will be launched. Here you can find a list of test cases stored.

![image](https://github.com/user-attachments/assets/ef97a1f3-4990-46c7-8acf-5f010d43f4eb)

## Step 3: Test Case

The "Test Case" allows new case to be built.

![image](https://github.com/user-attachments/assets/fb2019f0-20fe-4f50-9afb-b4eb10d2b89c)


## Step 4: New Test Case

Test case setup: to create new test case, click new test case.

![image](https://github.com/user-attachments/assets/ec149076-5b40-4749-b8b9-774171520249)

## Step 5: New Test Case via HAR

Create new test case, you can manually input the steps or directly import from HAR file. To create HAR file, please follow the guideline in [Set up mitmproxy](https://github.com/drasecurity/webtica-docs/wiki/Set-up-mitmproxy-(included-mitmdump)) to record a HAR file. 

![image](https://github.com/user-attachments/assets/ec4ab8c1-b7bf-4868-a284-3520c74d571a)

## Step 6: Import HAR

Click "Import from HAR file" and select the relevant HAR file from the local computer.

![image](https://github.com/user-attachments/assets/8b1b1d37-5e10-4d6c-9061-6f353035f272)

## Step 7: Preview HAR

Webtica will show preview of the content of HAR file. You can select and deselect URL to be put in the test case.

![image](https://github.com/user-attachments/assets/d6ace924-2187-4199-9d16-0e6ed064d9de)

## Step 8: Overview of Imported HAR

Preview of the HAR file. After importing from HAR file, you can preview and change the respective parameters for running. The list of URL will be shown in the chronological order as from the HAR file.

![image](https://github.com/user-attachments/assets/d7ad98cd-26e1-4a54-9e6c-f91dab8a496c)

The right pane will show the request headers, request body to be issued for the selected URL request.

![image](https://github.com/user-attachments/assets/1966b2cb-e3ed-485a-89aa-b9fb3fd88490)

 All the details can be changed now or later while the changes will be committed by pressing "Save" button.

![image](https://github.com/user-attachments/assets/d3f1ce72-b48f-423f-9177-b88489299da9)

![image](https://github.com/user-attachments/assets/222cae40-0303-48b3-b155-ae3b433b97ae)

### Assertion

In Webtica, assertions can be made to the response of the request, including path, status code, response header and so on. This allows test to be run against any unexpected value of the asserted fields.

![image](https://github.com/user-attachments/assets/40548641-3363-4fb1-a733-995fe5e576ef)

Different comparison operators are available to check against the assertion fields and values.

![image](https://github.com/user-attachments/assets/d0d210ca-5c43-4695-9da9-b28d91904107)

### Security Check

In Webtica, we have a stockpile of standard security check 

![image](https://github.com/user-attachments/assets/246f47b1-98a7-472f-b8cf-e8f113ca733b)

These security checks are built-in to assert a pre-set set of fields to verfiy if the specific URL request in the test case complies with the security check.

![image](https://github.com/user-attachments/assets/01212854-97ba-4773-81b2-ac9391589b9f)

### Logic Controller

In Webtica, we have different logic controller to control the execution flow of the running of the test case.

![image](https://github.com/user-attachments/assets/0cfb2e59-0a02-49a1-add7-05117fc20163)

While controller, can be used to run a specific test request a number of times.

![image](https://github.com/user-attachments/assets/c6551c98-9f73-47e6-b6bf-38be64911f5d)

Timeout controller, can be used to set limit on how much time to be spent on the specific request before timeout as running failure.

![image](https://github.com/user-attachments/assets/7b567a39-442c-4aee-81df-8c392837ccf8)

Forward QR code, specific URL request that will be shown with a QR code such as 2-Factor Verification or authentication flow.

![image](https://github.com/user-attachments/assets/fa7090a7-0cb5-4fd8-b997-00e58ff6835e)


## Step 9: QR Code 

In same step, as indicated by forward QR code, the QR code scanning page will be shown once the specific test request reached.

![image](https://github.com/user-attachments/assets/c1484007-632b-45c4-b5b4-b18b43783bbd)

Simply press "Start Auto-Refresh" to reload the QR code.

![image](https://github.com/user-attachments/assets/cfcf1639-a29d-4059-b593-b415c38cd1b5)

## Step 10: Test Result

Test Result Viewing, in test result, users can observe each test requests with their respective response header and response content.

![image](https://github.com/user-attachments/assets/d28633b9-e534-4332-864d-94a843bf0a1f)

## Step 11: Save/Test/NOW Test

Besides "Save" the HAR file, and "Test" to start trial of a test plan. You can use "NOW" to perform parallel running of the test plan where the result will be shown once finished. The "DELETE" button removes the current test plan.

![image](https://github.com/user-attachments/assets/eafc8923-5809-4c14-97cd-3327a6c2414b)

## Step 12: Miscellaneous: Settings, Organizations, Account Management

For further management information, please refer to:

[Webtica - Account Management](https://github.com/drasecurity/webtica-docs/wiki/Webtica-%E2%80%90-Account-Management)

[Webtica - Organization](https://github.com/drasecurity/webtica-docs/wiki/Webtica-%E2%80%90-Organization)

[Webtica - Settings](https://github.com/drasecurity/webtica-docs/wiki/Webtica-%E2%80%90-Settings)





