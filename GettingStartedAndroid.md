## System Requirements, Setup, and Installation Dependencies

## System Requirements  

* Java 8 or higher.
* Gradle 5.1.1 or higher.
* Android API 19 or higher.
* Android Studio.

## Setup

* Load Android Studio and select Check out project from Version ChatController
* Select GitHub from the dropdown list
* Enter your GitHub credentials, then click Login
* Fill out the repository form and click clone
* Once the project is cloned, navigate to App folder and open the project in
  Android Studio

## buid.gradle

1. #### Installation dependencies

```gradle
implementation "com.bold360ai-sdk.conversation:ui:3.2.4"
implementation "com.bold360ai-sdk.conversation:chatintegration:3.2.4"
implementation "com.bold360ai-sdk.conversation:engine:3.2.4"
implementation "com.bold360ai-sdk.core:sdkcore:3.2.4"
implementation "com.bold360ai-sdk.core:accessibility:3.2.4"

implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk7:1.3.31"
implementation "org.jetbrains.kotlinx:kotlinx-coroutines-android:1.2.1"
implementation "com.google.code.gson:gson:2.8.5"
implementation "android.arch.lifecycle:extensions:1.1.1"
```

2. #### Add the following to the `android{...}` defintions:
```gradle
android {
    
    kotlinOptions {
        freeCompilerArgs = ['-Xjvm-default=compatibility']
        jvmTarget = "1.8"
    }

    //overcome the following error: "More than one file was found with OS independent path..."
    packagingOptions{
        pickFirst 'META-INF/atomicfu.kotlin_module'
        
        // those may also be needed:
        pickFirst 'META-INF/main_debug.kotlin_module'
        pickFirst 'META-INF/main_release.kotlin_module'
    }
}
```
