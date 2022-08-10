# Access Emailing

The Access Emailer service is an internal API whose job is to send all types of emails to users.

The Access emailOTP service is an internal API whose job is to specifically send OTP code emails to users.

As of `1.0.3-beta`, all Access Emailing services only work for Google Accounts.

It is recommended that you create a new and separate Google Account for Access to use to send its emails, rather than you using your personal account. 

The [[Set-up Guide]] in this wiki briefly covers configuring the email and password that the Emailer and emailOTP services use (note that these two services are entirely separate; the former is used for all emails while the latter is used specifically for OTP emails). Since Google has disabled the `Less Secure Apps` feature, setting up your Google Account for Access is just a tad bit more complicated...

## About App Passwords

Since Google has disabled the `Less Secure Apps` feature, setting up your Google Account for Access is just a tad bit more complicated...

App Passwords is a feature that Google has made in their `myaccount.google.com` portal that allows Google Account owners with **2FA enabled** to generate specific passwords for programmatic applications, such as Access. 

## Setting up Access Emailing

Here are the steps to configuring your Google Account for Access:

### 1) Create a Google Account

This step is pretty straight-forward and self-explanatory. Head over to `accounts.google.com/signup` and create your new account with any email that you wish to use. I suggest having `noreply` in the email so that users that receive emails from Access can see that they should not reply to them.

### 2) Set-up 2FA

After creating your Google Account, go to `myaccount.google.com`. Ensure that you are viewing the `MyAccount` portal with the new Google account you just created.

On the left sidebar, click "Security". Click on the `2-Step Verification` button under `Signing in to Google` and then follow the procedure to enable 2FA.

![securitySelectedInSidebar](https://github.com/Prakhar896/Access/blob/main/assets/wiki/emailingPage/myAccountSidebar.png?raw=true)
> ABOVE: The "Security" section in the `MyAccount` sidebar.

### 3) Generate an App Password

After enabling 2FA, go to `myaccount.google.com/u/<account index>/apppasswords` or simply click `App Passwords` under `Signing in to Google` in the "Security" section.

Then, follow the procedure and generate an App Password (ensure that you use a custom label and call it "Access" for your identification purposes later on). Save the app password as soon as you see it in the yellow box, as you will never see it again.

![idealSigningInToGoogleSectionDisplay](https://github.com/Prakhar896/Access/blob/main/assets/wiki/emailingPage/idealSigninginToGoogleDisplay.png?raw=true)
> ABOVE: What the "Signing in to Google" display should look like after you have enabled 2FA and generated an App Password.

### 4) Feed data into .env file

And this is the last step! Now, all you have to do is set `AssignedSystemEmail` to the email of your Google Account and set `AccessEmailPassword` to the App Password you just generated.

![idealEnvFile](https://github.com/Prakhar896/Access/blob/main/assets/wiki/setupGuidePage/envFileExample.png?raw=true)
> ABOVE: What your .env file could look like after feeding in your Google Account data.

## How Emailing works

Access Emailer uses [`smtp`](https://www.tutorialspoint.com/what-is-smtp) to send emails. As of `1.0.3-beta`, these are all the types of emails the system uses Emailer and emailOTP to send:

- Login Alert (User-optional): An email is sent whenever an identity successfully logs into the Access Portal
- Folder Registration Confirmation: An email is sent whenever an identity registers an Access Folder in the Access Portal
- OTP Code: An email with an OTP code is sent whenever a user is attempting to create an Access Identity in order to verify their email
- File Deletion (User-optional): An email is sent whenever a file is deleted from an identity's Access Folder
- File Upload (User-optional): An email is sent whenever a file is upload to an identity's Access Folder
- Email Update Confirmation: An email is sent to confirm that the new email the user is trying to change to is in fact theirs
- Password Updated Notification: An email to notify the user of an identity that the password of their Access Identity was updated
- Password Reset Key: An email with a password reset key which is used by the user to reset the password of an Access Identity

Emails marked `User-optional` means that users can choose to stop or allow the sending of those email types to them. Users have the ability to do so in the `Emails` page in the `Settings` drop-down in the Access Portal.

By default, when an Access Identity is created, `File Deletion` and `File Upload` emails are off while `Login Alert` emails are on.

![sampleFolderRegisteredEmail](https://github.com/Prakhar896/Access/blob/main/assets/wiki/emailingPage/sampleFolderRegisteredEmail.png?raw=true)
> ABOVE: An example of a `Folder Registration Confirmation` email sent to the user of an identity with the username `p0705` who registered an Access Folder.

