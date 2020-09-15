Welcome to the TechWiki wiki!

_Notes:_

1. [Reset gitlab user password](https://docs.gitlab.com/ee/security/reset_user_password.html#how-to-reset-user-password)
2. [Fastlane for distributing beta builds](https://github.com/thecodingmachine/react-native-boilerplate/blob/master/docs/beta%20builds.md)
3. iOS Code Signing

Types Provisioning profiles and their use
There are 4 types: -
```
1. Development: - Used in development phase of the app to run the app on simulator and developer devices. (If a developer device is not in this list the in-development app can not be installed).

2. Ad Hoc: - Is provided to distribute the app to a known finite set of iOS devices outside the AppStore. These are very commonly used to distribute an app to testers via a third part testing service.

3 Enterprise:- Enable large enterprises to distribute inhouse applications to enterprise approved devices in a manner which is independent of the AppStore.

4 App Store:- Used for AppStore or for TestFlight.
```