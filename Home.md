Welcome to the pengichat-sdk-android wiki!

# Manual integration

## 1. Download and import modules
For manual integration download these files and import every one like new android module in your project.

[PengiChatSdk android core module](https://drive.google.com/file/d/1UFaV6xJFK9Z9g2HNHm2o8rysTT_bxN-B/view?usp=sharing)

[PengiChatSdk android firebase module](https://drive.google.com/file/d/1sa9YZL4NmNZhvQCrnUmrPWL5nScsv7EM/view?usp=sharing)


## 2. Root project files modifications
### 2.1 In your project root build.gradle file at the buildscript in your dependencies add:

`classpath 'com.google.gms:google-services:4.0.1'`

**Example**:

    buildscript {  

        repositories {
            //Make sure these lines are present
            jcenter()
            mavenCentral()
        }

        dependencies {
            //Make sure these lines are present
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

## 3 In your app level build.gradle file
### 3.1 Inside your "android { }" tag add:

    compileOptions {
       sourceCompatibility JavaVersion.VERSION_1_8
       targetCompatibility JavaVersion.VERSION_1_8
    }

**Example**:

    android {
    compileSdkVersion 28
    buildToolsVersion '27.0.3'
    defaultConfig {
        applicationId "co.keos.exampleapp"
        minSdkVersion 16
        targetSdkVersion 28
        versionCode 1
        versionName "1.0"
        testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }

        //For new codes version
        compileOptions {
            sourceCompatibility JavaVersion.VERSION_1_8
            targetCompatibility JavaVersion.VERSION_1_8
        }

    }

### 3.2 In your "repositories{}" tag add the Emojiicon library repository:

`maven { url "https://dl.bintray.com/hani-momanii/maven"}`


**Example**:

    repositories {
        maven {
            url "https://dl.bintray.com/hani-momanii/maven"
        }
    }

### 3.3 In your "dependencies {}" tag add some libraries used by the sdk
If you use appcompat:

`implementation 'com.android.support:appcompat-v7:'+ project.ANDROID_SUPPORT_VERSION`

***

For the main chat activity that uses ConstraintLayout:

`implementation 'com.android.support.constraint:constraint-layout:1.1.3'`

***

For some visual chat sdk components

`api 'com.android.support:recyclerview-v7:' + project.ANDROID_SUPPORT_VERSION`

***

For EmojiCompat used by the chat to show emoticons correctly 

    implementation "com.android.support:support-emoji:" + project.ANDROID_SUPPORT_VERSION
    implementation "com.android.support:support-emoji-appcompat:"+ project.ANDROID_SUPPORT_VERSION
    implementation "com.android.support:support-emoji-bundled:"+ project.ANDROID_SUPPORT_VERSION

***

Supernova Emoji library to improve user experience

    implementation 'hani.momanii.supernova_emoji_library:supernova-emoji-library:0.0.2'

***

Add Firebase dependency

    implementation 'com.google.firebase:firebase-core:16.0.1'

***

Compile the sdk module to be used

    api project(path: ':chat-sdk-firebase-adapter')

### 3.4 Add google services plugin at the end of the file
Reads the google-services configuration file

    apply plugin: 'com.google.gms.google-services'

## 4 Build your chat sdk resources and user interface. Make this changes in app "res" folder (app/src/main/res). 
### 4.1 In your drawable folder:
Create a new file called "**rounded_rectangle_green.xml**" and paste this:

    <?xml version="1.0" encoding="utf-8"?>
    <shape xmlns:android="http://schemas.android.com/apk/res/android"
    android:shape="rectangle" >

    <!-- View background color -->
    <solid
        android:color="#46B74F" >
    </solid>

    <!-- The radius makes the corners rounded -->
    <corners
        android:radius="20dp">
    </corners>
    </shape>

***
Create a new file called "**rounded_rectangle_orange.xml**" and paste this:

    <?xml version="1.0" encoding="utf-8"?>
    <shape xmlns:android="http://schemas.android.com/apk/res/android"
    android:shape="rectangle" >

    <!-- View background color -->
    <solid
        android:color="#FF6E00" >
    </solid>

    <!-- The radius makes the corners rounded -->
    <corners
        android:radius="20dp">
    </corners>
    </shape>




## 5 Prepare your app for the next
## 6 Build your MainActivity.java
## 7 Build your ChatActivity.java
## 8 Build your MessageListAdapter.java 
## 9 Build your Messages Holders
## 10 Build UtilsForApp.java to improve user experience and keep the order
## 11 Some final changes ready to go