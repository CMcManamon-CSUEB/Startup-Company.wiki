In the first stage of our strategy, we will release an app with two objectives: to crowdsource images of recyclable items, and to provide users information for recycling in their local area. We can develop the first iteration of the app in Android Studio on a Windows computer, using [Flutter](https://flutter.dev/) to design the interface. Flutter is free and open source, and enables rapid UI development. Google’s [Firebase](https://firebase.google.com/) is an app development platform. It would save us the trouble of setting up the app’s backend by ourselves, and as a benefit, the initial features are free, so we’d only have to pay as we go for whatever services we need, such as data hosting for image submissions. Firebase also gives us tools to test our software on a multitude of virtual and physical devices.

To reduce development time and expense for the iOS port, we can develop the app with the cross-platform language Dart. Development and testing of the iOS app will require a iOS computer.

Once the app is released to the public, we can monitor our user status through the [Google Play Developer Console](https://play.google.com/apps/publish) for Android devices, and through [App Analytics](https://developer.apple.com/app-store-connect/analytics/) on the Apple App Store.

Through Firebase, we can measure app usage and the size of the image database to see how far along we are towards meeting our goals.

[To do: testing; user feedback from various populous cities. How to measure results for 80/100 cities providing accurate data?]
