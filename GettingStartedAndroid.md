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

In the build.gradle file, add this line to the dependencies:

```java
   compile 'com.nanorep.devconversation:ui:rc1-2.2'
```  

In the strings.xml file, fill in the required values for account_name, knowledge_base, api_key, and server