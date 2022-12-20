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

![9](https://user-images.githubusercontent.com/6015358/208310286-85c84cdf-1392-4f97-96ba-347c82c6afe1.png)


8. Select "Save"

## Step 4: Using the Security Profile Client ID

1. Copy the **Client ID** from the security profile.

![7](https://user-images.githubusercontent.com/6015358/208309170-e6f7bb3c-b2d4-44f5-a987-a40248c3d895.png)

2. Paste it into the Plugin configuration Skill Management "Client ID" text input

![8](https://user-images.githubusercontent.com/6015358/208309212-89f5c1a6-64ed-4cd0-91ab-024db9deb89f.png)

3. Select the "Save" button


## Conclusion

By following these steps, you should now have a new security profile for access to your custom skill using Login with Amazon.



