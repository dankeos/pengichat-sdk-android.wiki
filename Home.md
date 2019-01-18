Welcome to the pengichat-sdk-android wiki!

# Manual integration

## 1. Download and import modules
For manual integration download these files and import every one like android module in your project.

[PengiChatSdk android core module](https://drive.google.com/file/d/1UFaV6xJFK9Z9g2HNHm2o8rysTT_bxN-B/view?usp=sharing)

[PengiChatSdk android firebase module](https://drive.google.com/file/d/1sa9YZL4NmNZhvQCrnUmrPWL5nScsv7EM/view?usp=sharing)

***

## 2. Root project modifications
### 2.1 In your project root build.gradle file at the buildscript in your dependencies add:

`classpath 'com.google.gms:google-services:4.0.1'`

**Example**:

buildscript {  

     dependencies {

         classpath 'com.android.tools.build:gradle:3.1.2'
         classpath 'com.google.gms:google-services:4.0.1'

     }

}

### 2.2 In your gradle.properties paste these 

    MIN_SDK = 16
    ANDROID_BUILD_TARGET_SDK_VERSION = 25
    ANDROID_COMPILE_SDK_VERSION = 28
    ANDROID_SUPPORT_VERSION = 28.0.0
    CHAT_SDK_VERSION = 1.0

### 2.3 In your settings.gradle file add the according modules that you already imported:
:chat-sdk-firebase-adapter

:chat-sdk-core

**Example**:
`include ':app',':chat-sdk-firebase-adapter',':chat-sdk-core'`


