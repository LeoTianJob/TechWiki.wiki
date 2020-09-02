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

**Or**

Go to your project folder and run:

```
cd android
./gradlew bundleRelease
```

The `.aab` file will be listed in 

```
project/android/app/build/outputs/bundle/release 
```

Go to Google Play and click `App Release` and upload your `app-release.aab`

![image](https://user-images.githubusercontent.com/17267466/91942612-cdc87880-ed2d-11ea-9590-01e9ae47cb67.png)

## Setup Google PlayStore Service Account

### Setup Google Service Account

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

![image](https://user-images.githubusercontent.com/17267466/91708457-ed3b9600-ebb3-11ea-8b62-249a35d3abc4.png)

8. Set **Service account name** and click **CREATE**.

![image](https://user-images.githubusercontent.com/17267466/91708635-2c69e700-ebb4-11ea-919d-bc6b04a4171e.png)

9. **Set a role** as **owner** in the next page and click **CONTINUE**

![image](https://user-images.githubusercontent.com/17267466/91707183-0b07fb80-ebb2-11ea-85da-5563716b8c3a.png)

10. Click **DONE** in the next page.

![image](https://user-images.githubusercontent.com/17267466/91707390-502c2d80-ebb2-11ea-9648-6f07f6d6fc3f.png)

11. You’ll see the new service account created. Click the account that you just created

![image](https://user-images.githubusercontent.com/17267466/91708227-9c2ba200-ebb3-11ea-98fb-f3429f5895f0.png)

12. In the service account page, click **ADD KEY** and select **Create new key**

![image](https://user-images.githubusercontent.com/17267466/91708986-b0bc6a00-ebb4-11ea-881b-99e5f677d7bc.png)

13. Choose **JSON** in the pop-up and **CREATE**. Download created **JSON** file and save it to your machine.

![image](https://user-images.githubusercontent.com/17267466/91710459-e1050800-ebb6-11ea-92c6-5ab083dab172.png)

14. Switch back to **Google Play Console** and now Click **Done**

![image](https://user-images.githubusercontent.com/17267466/91710820-74d6d400-ebb7-11ea-9e22-427288447409.png)

15. You will see the account that you created in the **Google API Console**. Click **GRANT ACCESS**.

![image](https://user-images.githubusercontent.com/17267466/91711053-d39c4d80-ebb7-11ea-9a6a-1f5e6912f0ee.png)

12. You’ll be redirected to the Users & Permissions page. The new service account should now be listed here.

![image](https://user-images.githubusercontent.com/17267466/91711171-0b0afa00-ebb8-11ea-859e-5d74b85bb8d2.png)

13. Give your service account permissions to publish apps on your behalf

   * Copypaste the service account email (you can find it in the JSON credentials)
   * Don't touch the roles
   * Specify which apps the service account should have access to.

![image](https://user-images.githubusercontent.com/17267466/91826174-ce9ad500-ec6f-11ea-8228-badba4984afc.png)

14. Run `./gradlew bootstrap` or some other GPP task to validate your setup

15. Now that you've successfully created the connection between GCP and Google Play, you can remove the Project Owner persmissions.

   * Go to your IAM Settings
   * Search for the service account you created
   * Click the edit icon (found at the end of the row)
   * In the permission selection panel that opens, click the trash icon to remove the owner role
   * Click Save

## Setup Gradle Play Publisher in the project

Open the project level **build.gradle (not app/build.gradle)** file and set the classpath `com.github.triplet.gradle:play-publisher:2.8.0`

```java
buildscript {
    ...
    dependencies {
        classpath('com.android.tools.build:gradle:4.0.1')
        classpath('com.github.triplet.gradle:play-publisher:2.8.0')
        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}

allprojects {
    repositories {
        mavenLocal()
        maven {
            // All of React Native (JS, Obj-C sources, Android binaries) is installed from npm
            url("$rootDir/../node_modules/react-native/android")
        }
        maven {
            // Android JSC is installed from npm
            url("$rootDir/../node_modules/jsc-android/dist")
        }

        google()
        jcenter()
        maven { url 'https://www.jitpack.io' }
    }
}
```

Now open **build.gradle(app/build.gradle)** file and add below line at the top of the file

```java
apply plugin: 'com.github.triplet.play'
```

Move the downloaded JSON file (at step 13 of previous section section) to 

```bash
mv play-store-key.json project/android/app
```

Add the below block to the file as well

```java
android {
    ...
}

play {
    serviceAccountCredentials = file("./play-store-key.json")
}

dependencies {
    ...
}
```

## Add .gitlab-ci.yml File

Now add the below `.gitlab-ci.yml` file at the root level of your project.

```bash
# This file is a template, and might need editing before it works on your project.
# Read more about this script on this blog post https://about.gitlab.com/2018/10/24/setting-up-gitlab-ci-for-android-projects/, by Jason Lenny
# If you are interested in using Android with FastLane for publishing take a look at the Android-Fastlane template.

image: openjdk:8-jdk

variables:

  # ANDROID_COMPILE_SDK is the version of Android you're compiling with.
  # It should match compileSdkVersion.
  ANDROID_COMPILE_SDK: "29"

  # ANDROID_BUILD_TOOLS is the version of the Android build tools you are using.
  # It should match buildToolsVersion.
  ANDROID_BUILD_TOOLS: "29.0.3"

  # It's what version of the command line tools we're going to download from the official site.
  # Official Site-> https://developer.android.com/studio/index.html
  # There, look down below at the cli tools only, sdk tools package is of format:
  #        commandlinetools-os_type-ANDROID_SDK_TOOLS_latest.zip
  # when the script was last modified for latest compileSdkVersion, it was which is written down below
  ANDROID_SDK_TOOLS: "6609375"

# Packages installation before running script
before_script:
  - apt-get --quiet update --yes
  - apt-get --quiet install --yes wget tar unzip lib32stdc++6 lib32z1
 
  - wget --quiet --output-document=/tmp/sdk-tools-linux.zip https://dl.google.com/android/repository/commandlinetools-linux-${ANDROID_SDK_TOOLS}_latest.zip
  - mkdir -p .android/cmdline-tools/
  - unzip /tmp/sdk-tools-linux.zip -d .android/cmdline-tools/

  #set up environment variables
  - export ANDROID_HOME=$PWD/.android
  - export PATH=$PATH:$PWD/.android/platform-tools/

  # Install platform tools and Android SDK for the compile target
  - echo y | .android/cmdline-tools/tools/bin/sdkmanager "platforms;android-${ANDROID_COMPILE_SDK}"

  - curl -sL https://deb.nodesource.com/setup_10.x | bash #Add Node Repo
  - apt-get install -y nodejs #Install NOde JS
  - npm install -g react-native-cli #Install React-Native CLI
  - npm install #Install npm packages
  - chmod +x android/gradlew #Provide permission for execution

stages:
  - build_release_android

build_release_android:
  stage: build_release_android
  script:
    #- mkdir /PlayJson
    #- "echo $PLAY_STORE_JSON > /PlayJson/play-store-key.json"
    - cd android && ./gradlew publishBundle
  only:
    - master
  artifacts:
    paths:
      - ./android/app/build/outputs/

```

Now push your code to the master branch of gitlab repository, you will see the pipline run as below: 

![image](https://user-images.githubusercontent.com/17267466/91999412-ed33c580-ed6e-11ea-9810-5a5ae8545db0.png)

After setting up the `.gitlab-ci.yml` file and see the success above, the new version of your android app will be published to Google Play by gitlab pipline.
