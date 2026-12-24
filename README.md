# [Sendbird](https://sendbird.com) UIKit Sample for Flutter

[![Platform](https://img.shields.io/badge/platform-flutter-blue)](https://flutter.dev/)
[![Language](https://img.shields.io/badge/language-dart-blue)](https://dart.dev/)

This sample demonstrates how you can use the [Sendbird UIKit for Flutter](https://github.com/sendbird/sendbird-uikit-flutter) in your own Flutter application.

## Setup

Run the sample and enter your Sendbird application ID on the login screen. To get the ID of your Sendbird application, sign in to the [Sendbird Dashboard](https://dashboard.sendbird.com), select the application, go to **Settings > Application > General**, and then check the Application ID.

### Create test users and access tokens

The sample signs in with a user ID and an access token. New Sendbird applications require an access token by default (**Settings > Application > Security > Access token permission > Deny login**), so keep that setting and create two test users with an access token in a **test application**.

Use the [Sendbird CLI](https://tools.docs.sendbird.com/readme/quickstart) 0.7.0 or later, which requires Node.js 22.23.4+ (22.x) or 24.22.1+ (24.x). In `sendbird setup`, select the application you use for this sample and save it as the default.

```bash
npm install -g @sendbird/cli@latest
sendbird setup
sendbird chat user create --user-id sample-alice --nickname "Sample Alice" --profile-url "" --issue-access-token true --secret-output ~/sample-alice.json --yes
sendbird chat user create --user-id sample-bob --nickname "Sample Bob" --profile-url "" --issue-access-token true --secret-output ~/sample-bob.json --yes
```

Each command saves the user to a new file in your home directory. Open the file, and use the `access_token` value to sign in. To chat between the two users, sign in as the other user on a second device or emulator.

To get a token for an existing user, run the following command. It replaces the user's current token. The output file must not exist yet, so use a new file name each time.

```bash
sendbird chat user token issue --id USER_ID --secret-output ~/USER_ID-token.json --yes
```

The sample saves the access token on the device after a successful sign-in and signs in automatically when the app restarts. Signing out deletes it. The sample does this because it has no server. **In production, get user tokens from your own server**, and don't put an access token in source code or in other files in the project.

If you leave **Access token** empty, the sample signs in with only the user ID. This works only in an application that allows signing in without a token.

### Allow retrieving the user list

The screens for creating a channel and inviting members show the users of your application. For security, new Sendbird applications turn off retrieving the user list by default, so turn it on only in a **test application**.

In the [Sendbird Dashboard](https://dashboard.sendbird.com), select your application, go to **Settings > Application > Security**, turn on **Allow retrieving user list** under **Access control list**, and select **Save**.

Or use the Sendbird CLI:

```bash
sendbird app sdk-acl set --allow-user-list-from-sdk true --yes
```

To turn it off again, run the command with `--allow-user-list-from-sdk false`.

> **Warning**: With this setting, anyone who can log in to your application can list your users. Don't use it in production.
