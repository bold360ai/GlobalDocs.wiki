## System Requirements, Setup, and Installation Dependencies

## System Requirements  

* Java 8 or higher.
* Gradle 4.6 or higher.
* Android API 19 or higher.
* Android Studio.

## Setup

* Load Android Studio and select Check out project from Version ChatController
* Select GitHub from the dropdown list
* Enter your GitHub credentials, then click Login
* Fill out the repository form and click clone
* Once the project is cloned, navigate to App folder and open the project in
  Android Studio

## Installation dependencies

#### In the build.gradle file, add the following to the dependencies:
<sup>**_<U>Current limitation</U>, imports are needed to all of listed below:_**</sup>

```gradle
implementation "com.nanorep.conversation:ui:3.2.1"

implementation "com.nanorep.conversation:chatintegration:3.2.1"
implementation "com.nanorep.conversation:engine:3.2.0"
implementation "com.nanorep.core:sdkcore:3.2.0"
implementation "com.nanorep.core:accessibility:3.2.0"
implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk7:1.3.20"
implementation "org.jetbrains.anko:anko-commons:0.10.8"

implementation "com.android.support:appcompat-v7:28.0.0"
implementation "com.android.support:design:28.0.0"
implementation "com.android.support.constraint:constraint-layout:1.1.3"
implementation "com.makeramen:roundedimageview:2.3.0"
implementation "org.jetbrains.kotlinx:kotlinx-coroutines-android:0.27.0-eap13"
implementation "com.google.code.gson:gson:2.8.2"
implementation "android.arch.lifecycle:extensions:1.1.1"
```

In the strings.xml file, fill in the required values for account_name, knowledge_base, api_key, and server