# Adding and Removing Users from Emby.AlexaController
Emby.AlexaController will not work unless Alexa knows who she is speaking to, it is important to make sure that Alexa recognizes your voice, and that your voice is added as a user in Emby.AlexaController.

**Note: Disabling a re-enabling your Alexa Skill in your Alexa App will invalidate all users, you will need to remove, and re-add all users if you disable the skill.**

## Step 1: Ensuring Alexa recognizes your voice
If you have not already familiarized your Alexa device with your voice, you will need to do this before setting up a user in Emby.AlexaController.
You can do this by saying "**Alexa, learn my voice**" to your Alexa device.

## Step 2: Adding your voice profile to Emby.AlexaController
1. Press the '**Create New User**' button in the Emby.AlexaController plugin under the '**Customization**' tab.

![image](https://user-images.githubusercontent.com/19337854/208671845-d8b0b82c-3bac-411b-93b1-fe66d30b8de8.png)


2. Go to your Alexa Device and say '**Alexa, Ask {custom skill invocation name} to learn my voice**'. Replace {custom skill invocation name} with your Alexa skills custom invocation name. Unless you have changed the default, the invocation name should be 'Home Theater'.

3. Once we receive a response from Alexa it should automatically update in Emby.AlexaController.

![image](https://user-images.githubusercontent.com/19337854/208672698-8ec6c7ce-cd6a-4163-8e02-e32a1c228bd2.png)

4. Select a nickname for the user if desired, and change the account from the dropdown list that the user consumes content through. _(This is how Emby.AlexaController knows how to enforce Parental Control rules)._

5. Press the '**Save**' button to add the new user.

6. The user should now appear in the Table under the '**Personalization**' header of Emby.AlexaController.

![image](https://user-images.githubusercontent.com/19337854/208673394-eb946b19-2b95-40c4-a9b8-4f1ac432eb2d.png)

## Step 3: Removing Users (Optional)
1. To remove a user, press the 'Delete User' button next to the user you want to remove.

## Conclusion
By following the above steps, you should now see your Alexa Voice Profile linked to Alexa.EmbyController.