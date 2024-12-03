# Credentials Generation Guide
Mobile app development requires comprehensive credential management across multiple platforms. These credentials enable secure authentication, app signing, and service integration, serving as critical infrastructure for deployment and functionality.

***
### Firebase and Google Services Credentials
Firebase credentials are essential for integrating Firebase services such as Firebase Analytics and Firebase App Distribution into our mobile wallet app.
> \[!NOTE]
> Firebase Analytics: Firebase helps us track user interactions and app performance.\
> Firebase App Distribution: This allows us to distribute pre-release versions of your app to testers and get feedback before releasing it to the public.

**Service Account Key - [FIREBASECREDS]** \
   Authentication for Firebase services, Secure access to Firebase APIs, and enable backend services like authentication, database, storage

- How to create them
  - Open Firebase Console
  - Select/Create Project
  - Go to Project Settings > Service Accounts
  - Click "Generate New Private Key"
  - Save JSON file securely

**Google Services [GOOGLESERVICES]** \
This enables app-specific configurations for tracking app performance metrics and configuring Firebase services

- How to create them:
  - Go to the Firebase Console.
  - Create a new project or select an existing one.
  - Under "Your apps," select your Android app in the project settings.
  - Download the google-services.json file and add it to the mifospay-android/ directory of your project. \

This file contains Firebase configuration and allows our app to communicate with Firebase services.

***

### Play Store Credentials
**Play Console Key [PLAYSTORECREDS]**\
This credential is required for uploading new versions, updating app details, and managing app stage directly from CI and CLI.

- How to create them
  - Go to Google Play Console
  - Click on "Setup" in left menu
  - Select "API access"
  - Click "Create Service Account"
  - Choose "Google Cloud Platform"
  - Follow Google's service account creation wizard
  - Download JSON key file
  - Add service account to Play Console with required permissions


***

### App Signing
In Android, a keystore is used to sign our APK (or AAB) files, ensuring that only we can release updates to our app. There are two types of keystores:

> \[!IMPORTANT]
> KEYSTORE_NAME - File name of the Keystore

**Keystore Credentials (ORIGINAL_KEYSTORE, UPLOAD_KEYSTORE)**

a. **Original Keystore [ORIGINAL_KEYSTORE]** \
   This is the keystore you use to sign internal builds (such as when you're testing or building your app). It's typically used during the development 
   cycle to ensure the integrity of your app during internal distribution. \

  - ORIGINAL_KEYSTORE_ALIAS: The alias is a unique identifier for the key inside the keystore.
  - ORIGINAL_KEYSTORE_ALIAS_PASSWORD: This is the password for the key alias.
  - ORIGINAL_KEYSTORE_FILE: The actual keystore file.
  - ORIGINAL_KEYSTORE_FILE_PASSWORD: The password for the keystore file itself.

  **Why use it?** \
    We need it for internal testing and debug builds, where we don't need to worry about the app being publicly distributed yet.
    It’s also helpful when testing features like Firebase Analytics or Firebase App Distribution before releasing the app to a wider audience.

  **How to create them:** \
    - Create a keystore using Android Studio or from the command line using keytool. \
    - For example, run: \
      `keytool -genkey -v -keystore original_keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias original_key_alias` \
    Store the keystore file in a secure location and note the alias and passwords you create.

b. **Upload Keystore [UPLOAD_KEYSTORE]** \
   This keystore is used for uploading the app to the Google Play Store. The upload keystore is specifically required when submitting your app's APK/AAB 
   to the Play Store for production releases.

  - UPLOAD_KEYSTORE_ALIAS: The alias for the key we use to sign your app for Play Store release.
  - UPLOAD_KEYSTORE_ALIAS_PASSWORD: The password for the alias.
  - UPLOAD_KEYSTORE_FILE: The file containing the keystore used to sign your app for production.
  - UPLOAD_KEYSTORE_FILE_PASSWORD: The password for the keystore file.

  **Why use it?** \
    The Play Store requires that the app is signed with a secure key when it’s uploaded for public release.
    Using a separate upload keystore allows you to securely upload to Play Store without exposing your original keystore, which you should keep safe to 
    sign future updates.

  **How to create them:** \
    Follow the same process as the original keystore but with different aliases and passwords.