##  Create an application on Google Play.
##  Generate and register a new upload key:


1. Go to `[project name]/android/app/` folder and run:

```bash
keytool -genkeypair -alias upload -keyalg RSA -keysize 2048 -validity 9125 -keystore keystore.jks
```

* This key must be a 2048 bit RSA key and have 25-year validity.

2. Export the certificate for that key to PEM format:

```bash
keytool -export -rfc -alias upload -file upload_certificate.pem -keystore keystore.jks 
```

## Set Sign In Config

Reference: https://reactnative.dev/docs/signed-apk-android

1. Place the `keystore.jks` file under the `android/app` directory in your project folder
2. Edit the file `~/.gradle/gradle.properties` or `android/gradle.properties`, and add the following (replace ***** with the correct keystore password, alias and key password),

```
MYAPP_UPLOAD_STORE_FILE=keystore.jks
MYAPP_UPLOAD_KEY_ALIAS=upload
MYAPP_UPLOAD_STORE_PASSWORD=*****
MYAPP_UPLOAD_KEY_PASSWORD=*****
```

## Adding signing config to your app's Gradle config
The last configuration step that needs to be done is to setup release builds to be signed using upload key. Edit the file `android/app/build.gradle` in your project folder, and add the signing config,

```
...
android {
    ...
    defaultConfig { ... }
    signingConfigs {
        release {
            storeFile file(MYAPP_UPLOAD_STORE_FILE)
            storePassword MYAPP_UPLOAD_STORE_PASSWORD
            keyAlias MYAPP_UPLOAD_KEY_ALIAS
            keyPassword MYAPP_UPLOAD_KEY_PASSWORD
        }
    }
    buildTypes {
        release {
            ...
            signingConfig signingConfigs.release
        }
    }
}
...
```

## Upload first version of android app to Google Play

Open Android Studio and Click **Build > Generate Signed Bundle/APK...**


## Setup Google PlayStore Service Account

1. First, Open the Google Play Console
2. Select the Settings tab
3. Expand the Developer account option
4. Select API access option. Please be aware that this page could take a few minutes to load.
5. Click **Create Service Account**. This will open a pop-up.
6. Click **Google API Console** in the pop-up. This will open a new tab in your browser.
7. Click Create service account. This will open a pop-up. Set Service account name as you wish, Select Role: Owner, and select KeyType: JSON
8. Click Create. A file named “Google Play Android Developer-XXXXXXXXXX.json” will start to download. Save this JSON file. Depending on your browser settings, the file may start to download automatically or ask you for permission to start the download.
9. Close the pop-up. You’ll see the new service account created. You can close this tab now.
10. Switch back to the pop-up you left open at step 5. Now click Done.
11. Under the section Service Accounts → Permissions, click Grant access.
12. You’ll be redirected to the Users & Permissions page. The new service account should now be listed here.