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
