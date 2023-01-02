# Creating a new Security Profile to automatically update the Emby.AlexaController skill

The Skills Management API is a secure way to access Alexa Skills using Login with Amazon. To use Login with Amazon and the Emby.AlexaController, you will need to create a security profile in the amazon.developer.com developer console.

## Step 1: Go to the developer.amazon.com Security Profile Management 

1. Go to the [Security Profile Management](https://developer.amazon.com/settings/console/securityprofile/overview.html), or click on the link provided in the Plugin configuration page.

2. Sign in to your Amazon account using your email address and password.

<img src="https://user-images.githubusercontent.com/6015358/208315448-8551148a-4cc3-41be-882b-771c7d59d205.png" width="500" />



## Step 2: Create a New Security Profile

1. Click on the "Create a new security profile" button.

![1](https://user-images.githubusercontent.com/6015358/208308665-74f2abe9-3c80-46a1-805b-14fa7ab5e9a9.png)


![1 5](https://user-images.githubusercontent.com/6015358/208308727-48972af4-06c6-4851-a42c-c65cc2f2a719.png)


2. Enter the **Security Profile Name**:  "AlexaEmbyController".

3. Enter the **Security Profile Description**: "Update Alexa Custom Skill for Emby"


![1 6](https://user-images.githubusercontent.com/6015358/208308785-d79703eb-4066-4687-9132-f95154b7675b.png)

4. Click on the "Save" button to create your security profile.


## Step 3: Set Up the AlexaEmbyController - Security Profile

1. Click the newly created "AlexaEmbyController"


![2](https://user-images.githubusercontent.com/6015358/208308843-0c834174-e597-4811-81aa-03cac4ab5e56.png)


2. Select the "Web Settings" tab in the Security Profile Management window, and select the "Edit" button.

![3](https://user-images.githubusercontent.com/6015358/208309065-50626aa2-4d84-471e-97d8-0971d136c7fb.png)

4. Locate the "Allowed Origins", and "Allowed Return Urls" text inputs.

![4](https://user-images.githubusercontent.com/6015358/208308964-675a1a66-c16d-492c-b5cd-ea4f5b0119a2.png)


5. Back inside the Emby Plugin configuration "Skill Management" tab, select the "Amazon Security Profile" button.

![6](https://user-images.githubusercontent.com/6015358/208308859-48d7749e-b103-4342-820a-8b3c58c0663a.png)

6. Copy the "Allowed Origin" data (your domain name) from the open dialog, into the "Allowed Origin" text input of your "AlexaEmbyController" security profile.

7. Copy the "Allowed Return URLs" data from the dialoginto the "Allowed Return URLs" text input of your "AlexaEmbyController" security profile.

![image](https://user-images.githubusercontent.com/19337854/210225882-7d28912f-9b9d-4470-9e25-53a712d9ef4d.png)

8. Select "Save"

## Step 4: Enable Login with Amazon with the new Security Profile

1. Head over to the "Login with Amazon" tab in the developer console.

![head_over_to_login](https://user-images.githubusercontent.com/6015358/209443239-b6a37d69-b83b-4f8f-9918-fc55186b304f.png)

2.Locate the drop-down "Select a Security Profile"

![head_over_to_login_2](https://user-images.githubusercontent.com/6015358/209443262-1fba47fa-8d67-40f2-a92e-d6f091c33ac1.png)

3. Select the newly created "AlexaEmbyController" security profile, and press the "Confirm" button.

![head_over_to_login_3](https://user-images.githubusercontent.com/6015358/209443285-53a9667f-e72a-493a-a879-0e99f66fae30.png)

4. The page will display a new modal popup asking for a "Consent Privacy Notice URL".

![head_over_to_login_4](https://user-images.githubusercontent.com/6015358/209443323-352a2751-451e-4e31-b5da-cbcc6ee1480a.png)

5. You may enter a link to a personal Consent or Privacy notice if you wish, or simply enter a dummy url: **"https://example.com/privacy.html"**.

6. Press "Save"

![head_over_to_login_5](https://user-images.githubusercontent.com/6015358/209443372-a9ec81f2-355c-4590-a974-88124bd6cf2e.png)

The security profile is now setup for Login with Amazon.

## Step 5: Using the Security Profile Client ID in Emby.AlexaController to access Alexa securely.

1. Copy the **Client ID** from the security profile.

![7](https://user-images.githubusercontent.com/6015358/208309170-e6f7bb3c-b2d4-44f5-a987-a40248c3d895.png)

2. Paste it into the Plugin configuration Skill Management "Client ID" text input

![8](https://user-images.githubusercontent.com/6015358/208309212-89f5c1a6-64ed-4cd0-91ab-024db9deb89f.png)

3. Select the "Save" button



## Conclusion

By following these steps, you should now have a new security profile for access to your custom skill using Login with Amazon.



