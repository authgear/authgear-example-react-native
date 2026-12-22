# Authgear sample for React Native

This repo demonstrates how to add authentication to an React Native app using Authgear.

## Project setup

### Create Free Authgear Account
1. Goto [https://portal.authgear.com](https://portal.authgear.com) and create a free account (or login to your existing account).

2. Then navigate to Applications and create a new client application of type Native App.

### Configuration

Download/clone the code from this repo then update the configuration.

The project needs to be configured with your Authgear client application's **Endpoint** and **Client ID** in order for the authentication flow to work.

To do this, create a `.env` file in the root directory of the project then copy and paste the content of `.env.template` to it. 

Add the values for your own Authgear client application's Client ID and Endpoint in the corresponding key.

To run this example app, add the following URI to your Authgear client application's Authorized Redirect URI:

- `com.authgear.example.rn://host/path`

### Requirements

- Node.js 22.11 or later
- React Native 0.89.1 and `@authgear/react-native` 7.3.0 (installed by `npm install`)
- iOS 15.1 or later
- Android 7.0 (API level 24) or later

To test the app on iOS or Android, run the following commands:
**Install dependencies**
```
npm install
npx react-native spm update
```

The iOS app uses Swift Package Manager, so you do not need CocoaPods or `pod install`. `npx react-native spm update` downloads React Native for iOS and sets up the Swift packages, which are not committed. Run it again after you upgrade React Native.

**Run on iOS**
```
npm run ios
```
**Run on Android**
```
npm run android
```

## What is Authgear?

[Authgear](https://www.authgear.com/) is a highly adaptable identity-as-a-service (IDaaS) platform for web and mobile applications.
Authgear makes user authentication easier and faster to implement by integrating it into various types of applications - from single-page web apps to mobile applications to API services.

### Key Features

- Zero trust authentication architecture with [OpenID Connect](https://openid.net/developers/how-connect-works/) (OIDC) standard.
- Easy-to-use interfaces for user registration and login, including email, phone, username as login ID, and password, OTP, magic links, etc for authentication.
- Support a wide range of identity providers, such as [Google](https://developers.google.com/identity), [Apple](https://support.apple.com/en-gb/guide/deployment/depa64848f3a/web), and [Azure Active Directory](https://azure.microsoft.com/en-gb/products/active-directory/) (AD).
- Support biometric login on mobile, Passkeys, and Multi-Factor Authentication (MFA) such as SMS/email-based verification and authenticator apps with TOTP.

## Documentation

View other Authgear Documentation at [https://docs.authgear.com/](https://docs.authgear.com/)
