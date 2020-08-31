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

2. Select the **Settings** tab

![image](https://user-images.githubusercontent.com/17267466/91703334-97afbb00-ebac-11ea-81ee-172668773cea.png)

3. Expand the **Developer account** option

4. Select **API access** option.

![image](https://user-images.githubusercontent.com/17267466/91704126-c0848000-ebad-11ea-876a-23466cd06a7b.png)

5. Click **Create Service Account**. This will open a pop-up.

![image](https://user-images.githubusercontent.com/17267466/91704958-dcd4ec80-ebae-11ea-8162-dcd5091d380c.png)

6. Click **Google API Console** in the pop-up. This will open a new tab in your browser.

![image](https://user-images.githubusercontent.com/17267466/91705843-1bb77200-ebb0-11ea-80a2-43a71aba7014.png)

7. Click **Create service account**. This will open a pop-up.

![image](https://user-images.githubusercontent.com/17267466/91706370-e4959080-ebb0-11ea-986f-39b3478c1732.png)

8. Set **Service account name** and click **Create**.

![image](https://user-images.githubusercontent.com/17267466/91706839-887f3c00-ebb1-11ea-8cd1-731e4ea4bef7.png)

9. **Set a role** as **owner** in the next page and click **CONTINUE**

![image](https://user-images.githubusercontent.com/17267466/91707183-0b07fb80-ebb2-11ea-85da-5563716b8c3a.png)

10. Click **DONE** in the next page.

![image](https://user-images.githubusercontent.com/17267466/91707390-502c2d80-ebb2-11ea-9648-6f07f6d6fc3f.png)

11. You’ll see the new service account created. Click the account that you just created

![image](https://user-images.githubusercontent.com/17267466/91708227-9c2ba200-ebb3-11ea-98fb-f3429f5895f0.png)

10. Switch back to the pop-up you left open at step 5. Now click Done.
11. Under the section Service Accounts → Permissions, click Grant access.
12. You’ll be redirected to the Users & Permissions page. The new service account should now be listed here.