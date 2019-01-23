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

## 4 Prepare your app for the next
1. Download your "google-services.json" file from Pengi or ask for it to Keos. 
2. Move the "google-services.json" file at your app level folder. 
3. Create a new package called "**chat**" at your MainActivity.java level file package.
4. Inside your **chat package** create a new class file called "**ChatActivity.java**" extends from Activity.
5. Inside your **chat package** create a new class file called "**MessageListAdapter.java**" extends from  RecyclerView.Adapter.
6. Inside your **chat package** create a new class file called "**ReceivedMessageHolder.java**" extends from  RecyclerView.ViewHolder.
7. Inside your **chat package** create a new class file called "**SentMessageHolder.java**" extends from RecyclerView.ViewHolder
8. Inside your **chat package** create a new class file called "**UtilsForApp.java**" 

## 5 Build your chat sdk resources and user interface. Make this changes in app "res" folder (app/src/main/res). 
### 5.1 In your drawable folder:

**Creating a list item for each message**

Use a separate XML file to define the layout of each item (i.e. message) for ListViews and RecyclerViews. It is common practice for each message to contain the sender’s name, their profile image, and a timestamp.

![individualMessages](https://blog.sendbird.com/hs-fs/hubfs/Imported_Blog_Media/Screen-Shot-2017-04-04-at-5_09_24-PM.png?width=536&height=192&name=Screen-Shot-2017-04-04-at-5_09_24-PM.png)

Since the chat bubble's alignment typically indicates the message's owner, it could be redundant to display the sender's profile image and name for every message. In the above image, for example, the right-aligned chat bubble indicates that it belongs to the sender, so we need not include the image or name. Most chat clients choose to discard these components altogether. We will do the same by creating two different ViewHolder's:

1. SentMessageHolder for messages that “I” have sent
2. ReceivedMessageHolder for messages sent by others

To create the above image, we must first create a chat bubble in an XML file. Once again, this is surprisingly simple:

1. Set a rounded rectangle as the background for TextView
2. Adjust the paddings
3. Align the text


Create a new drawable resource file called "**rounded_rectangle_orange.xml**" and paste this:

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


We now have a handsome chat bubble housing the message.

![roundedOrange](https://blog.sendbird.com/hs-fs/hubfs/Imported_Blog_Media/Screen-Shot-2017-04-04-at-5_19_36-PM.png?width=271&height=69&name=Screen-Shot-2017-04-04-at-5_19_36-PM.png)

***

Create a new drawable resource file called "**rounded_rectangle_green.xml**":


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


You can appropriately position the other TextViews using constraints. Be sure to create two more constraints before moving on:

1. Be sure to set your root layout’s height to wrap_content, so it can accommodate messages containing a single line and messages containing more than a single line
2. Set the message body’s max_width to an appropriate threshold. Without this constraint, the chat bubble will fill the entire screen's width, and will look clumsy.

### 5.2 In your "layout" folder make this changes:

In your **activity_main.xml** or your **main activity layout** paste the chat button that will be the trigger for the conversations between agent and client:

Add an id to your root main layout TAG (ConstraintLayout, LinearLayout or another):

`android:id="@+id/mainConstraintLayout" `

**Example**
Your main or root tag most to be like this:

    <?xml version="1.0" encoding="utf-8"?>
    <android.support.constraint.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity"
    android:id="@+id/mainConstraintLayout">

***
Paste the main chat trigger button to your main activity, just inside your root tag.

    <Button
        android:id="@+id/chatButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_centerHorizontal="true"
        android:layout_marginBottom="8dp"
        android:layout_marginEnd="8dp"
        android:layout_marginStart="8dp"
        android:layout_marginTop="8dp"
        android:gravity="center"
        android:text="@string/agent_chat_online"
        android:textAlignment="center"
        android:visibility="gone"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />
 
***
Create a new resource layout file called "**activity_message_list.xml**" for the main chat activity layout.

In this tutorial, we'll create a dedicated activity to host our messages. Let's call it MessageListActivity. The primary component in this activity is a RecyclerView that fills most of the screen. To keep ahead of the curve, a ConstraintLayout will be used as the root ViewGroup.

In addition to displaying message history, chat UIs typically allow the user to send messages through a chatbox. We'll position this chatbox at the bottom of the screen using constraints. This will anchor it to the soft input keyboard that pops up when the user types.

`/layout/activity_message_list.xml`


    <?xml version="1.0" encoding="utf-8"?>
    <android.support.constraint.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:emojicon="http://schemas.android.com/apk/res-auto"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:id="@+id/allContainer">

    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="@string/pengi_welcome_message"
        android:id="@+id/welcomeText"
        android:textAlignment="center"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        android:layout_marginTop="50dp"/>

    <android.support.v7.widget.RecyclerView
        android:id="@+id/reyclerview_message_list"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:layout_constraintBottom_toTopOf="@+id/lineaDelgada"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        android:paddingTop="125dp"
        android:paddingBottom="10dp"
        >
    </android.support.v7.widget.RecyclerView>

    <!-- A horizontal line between the chatbox and RecyclerView -->
    <View
        android:id="@+id/lineaDelgada"
        android:layout_width="0dp"
        android:layout_height="2dp"
        android:background="#dfdfdf"
        android:layout_marginBottom="0dp"
        app:layout_constraintBottom_toTopOf="@id/layout_chatbox"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"/>

    <LinearLayout
        android:id="@+id/layout_chatbox"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:background="#ffffff"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintLeft_toLeftOf="parent">

        <ImageView
            android:id="@+id/emoji_btn"
            android:layout_width="40dp"
            android:layout_height="40dp"
            android:clickable="true"
            android:padding="4dp"
            android:src="@drawable/smiley"
            app:layout_constraintLeft_toLeftOf="@id/edittext_chatbox"
            android:focusable="true" />

        <hani.momanii.supernova_emoji_library.Helper.EmojiconEditText
            android:id="@+id/edittext_chatbox"
            android:hint="@string/write_your_message"
            android:layout_gravity="center"
            android:layout_width="0dp"
            android:layout_weight="1"
            android:layout_height="wrap_content"
            emojicon:emojiconSize="28sp" />

        <ImageView
            android:id="@+id/submit_btn"
            android:layout_width="40dp"
            android:layout_height="40dp"
            android:gravity="center"
            android:padding="4dp"
            android:src="@android:drawable/ic_menu_send" />

    </LinearLayout>

    <Toolbar
        android:id="@+id/toolbar"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">
    </Toolbar>

    </android.support.constraint.ConstraintLayout>


This creates two elements:

1. A flexible chatbox that expands according to the length of the message being typed
2. A RecyclerView that designates the remaining space to past messages

It will look like the following image:

![activity_message_list.xml](https://blog.sendbird.com/hs-fs/hubfs/Imported_Blog_Media/device-2017-04-04-141938.png?width=270&height=430&name=device-2017-04-04-141938.png)



***
Now let's apply this model to both the received and sent messages.

Create a new resource layout file called "**item_message_received.xml**" for the received messages:

    <?xml version="1.0" encoding="utf-8"?>
    <android.support.constraint.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:paddingTop="8dp">

    <ImageView
        android:id="@+id/image_message_profile"
        android:layout_width="32dp"
        android:layout_height="32dp"
        app:layout_constraintTop_toTopOf="parent"
        android:layout_marginStart="8dp"
        app:layout_constraintLeft_toLeftOf="parent" android:visibility="gone" />

    <TextView
        android:id="@+id/text_message_name"
        android:text="@string/name_from"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="12sp"
        app:layout_constraintLeft_toRightOf="@+id/image_message_profile"
        android:layout_marginStart="8dp"
        app:layout_constraintTop_toTopOf="parent"
        android:layout_marginTop="4dp" />

    <android.support.text.emoji.widget.EmojiTextView
        android:id="@+id/text_message_body"
        android:text="@string/hi_from"
        android:background="@drawable/rounded_rectangle_orange"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:maxWidth="240dp"
        android:padding="8dp"
        android:textColor="#ffffff"
        android:layout_marginTop="4dp"
        app:layout_constraintTop_toBottomOf="@+id/text_message_name"
        app:layout_constraintLeft_toRightOf="@+id/image_message_profile"
        android:layout_marginStart="8dp"
        android:textAppearance="@style/TextAppearance.AppCompat.Medium"
        android:autoLink="web"/>

    <TextView
        android:id="@+id/text_message_time"
        android:text="@string/time_from"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="10sp"
        app:layout_constraintLeft_toRightOf="@+id/text_message_body"
        android:layout_marginStart="4dp"
        app:layout_constraintBottom_toBottomOf="@+id/text_message_body" />

    </android.support.constraint.ConstraintLayout>

This produces the following image for received messages.

![received](https://blog.sendbird.com/hs-fs/hubfs/Imported_Blog_Media/Screen-Shot-2017-04-04-at-5_25_31-PM-1.png?width=720&height=118&name=Screen-Shot-2017-04-04-at-5_25_31-PM-1.png)


***

**Sent Messages**

For sent messages, align the chat bubble to the right, and remove the sender's name and profile image.

Create a new resource layout file called "**item_message_sent.xml**" for the sent messages and paste this:

    <?xml version="1.0" encoding="utf-8"?>
    <android.support.constraint.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:emojicon="http://schemas.android.com/apk/res-auto"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:paddingTop="8dp">


    <TextView
        android:id="@+id/text_message_name"
        android:text="@string/me_from_text"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="12sp"
        android:layout_marginEnd="8dp"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintBottom_toTopOf="@+id/text_message_body"
        android:layout_marginTop="4dp"
        />

    <android.support.text.emoji.widget.EmojiTextView
        android:id="@+id/text_message_body"
        android:text="@string/hello_sent"
        android:background="@drawable/rounded_rectangle_green"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:maxWidth="240dp"
        android:padding="8dp"
        android:textColor="#ffffff"
        android:layout_marginEnd="8dp"
        app:layout_constraintTop_toBottomOf="@+id/text_message_name"
        app:layout_constraintRight_toRightOf="parent"
        android:textAppearance="@style/TextAppearance.AppCompat.Medium"
        android:autoLink="web" />

    <TextView
        android:id="@+id/text_message_time"
        android:text="@string/time_sent"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="10sp"
        android:layout_marginEnd="4dp"
        app:layout_constraintBottom_toBottomOf="@+id/text_message_body"
        app:layout_constraintRight_toLeftOf="@+id/text_message_body" />

    </android.support.constraint.ConstraintLayout>

***

Now you should create the "**popup_window.xml**" resource layout file and paste this:

    <?xml version="1.0" encoding="utf-8"?>
    <RelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/rl_custom_layout"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#000"
    >

    <TextView
        android:id="@+id/tv"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:text="@string/sample_popup_text"
        android:textAlignment="center"
        android:gravity="clip_horizontal"
        android:layout_marginTop="50dp"
        android:padding="25sp"
        android:textColor="#FFF"
        />

    <Button
        android:id="@+id/ib_close"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/closebutton_text"
        android:layout_below="@id/continuarButton"
        android:background="@null"
        android:layout_centerHorizontal="true"
        android:visibility="gone"
        android:textAlignment="center"
        android:textColor="#FFF"
        />

    <Button
        android:id="@+id/continuarButton"
        android:text="@string/continuebutton_text"
        android:layout_centerVertical="true"
        android:layout_centerInParent="true"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:visibility="gone"
        />

    </RelativeLayout>

### 5.3 In your "menu" folder (if res/menu not exist create it first). Create a new file called "**chatmenu.xml**" for the close chat button and paste this:

**Make sure your package name or the path to your ChatActivity is correct**

    <menu xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    tools:context="co.keos.exampleapp.chat.ChatActivity" >

    <item
        android:id="@+id/close_chat"
        android:title="@string/exitbutton_chat_text"
        app:showAsAction="ifRoom"/>

    </menu>

### 5.4 In your values folder make these changes:
In your "values/strings.xml" file paste this:

    <string name="agent_chat_online">Chat online</string>
    <string name="helloBusiness">Hi! MyApplication use PengiChat SDK for android. Try it free! See how your customers and your company can use it for different purposes: customer care, technical support, sales and much more....</string>
    <string name="write_your_message">Write your message</string>
    <string name="pengi_welcome_message">Welcome message</string>
    <string name="name_from">John Doe</string>
    <string name="hi_from">hi man, how are you?</string>
    <string name="time_from">11:40</string>
    <string name="hello_sent">hello, hello!</string>
    <string name="time_sent">11:40</string>
    <string name="sample_popup_text">This is a sample popup window.</string>
    <string name="closebutton_text">Exit</string>
    <string name="continuebutton_text">Continue chat</string>
    <string name="exitbutton_chat_text">Close chat</string>
    <string name="me_from_text">Me</string>

 
***
In your "values/styles.xml" file paste this inside the <resources><style> TAG:

`<item name="android:windowActionBar">true</item>`

Example:

    <resources>
    <!-- Base application theme. -->
    <style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
        <!-- Customize your theme here. -->
        **<item name="android:windowActionBar">true</item>**
        <item name="colorPrimary">@color/colorPrimary</item>
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item>
        <item name="colorAccent">@color/colorAccent</item>
    </style>
    </resources>

## 6 Prepare your ChatActivity.java file

### 6.1 Copy and paste the imports

    import android.annotation.SuppressLint;
    import android.app.Activity;
    import android.os.Build;
    import android.os.Bundle;
    import android.support.annotation.Nullable;
    import android.support.annotation.RequiresApi;
    import android.support.v7.widget.LinearLayoutManager;
    import android.support.v7.widget.RecyclerView;
    import android.view.Menu;
    import android.view.MenuItem;
    import android.view.View;
    import android.widget.ImageView;
    import android.widget.TextView;
    import android.widget.Toast;
    import android.widget.Toolbar;
    import java.util.List;

**Make sure you import these**

    import co.chatsdk.chat.ChatActionsCallback;
    import co.chatsdk.chat.Message;
    import co.chatsdk.firebase.generalfunc.PengiFunctions;
    import hani.momanii.supernova_emoji_library.Helper.EmojiconEditText;
    import hani.momanii.supernova_emoji_library.Helper.EmojiconTextView;

**Make sure you import the "R" from your correct package: in my case the package name is "co.keos.exampleapp"**

    import co.keos.exampleapp.R;

### 6.2 Class changes
Make sure your ChatActivity extends of Activity. Your ChatActivity should looks like this:

    /**
     * This class is the main chat activity, here is where the client and the agent will
     * match and they will talk
     */
    public class ChatActivity extends Activity{
        private static final String TAG = "ChatActivity";
        private EmojiconEditText textFieldChat;
        @SuppressLint("StaticFieldLeak")
        private static PengiFunctions chatFunctions;
        private boolean hold = false;
        private RecyclerView mMessageRecycler;
        private static MessageListAdapter mMessageAdapter;
        private static List<Message> messageList;
        private TextView welcomeContainer;
        private Activity mActivity;
        EmojiconTextView textView;
        View rootView;
        ImageView submitButton;
        ImageView emojiImageView;
        boolean isClosingChatOnPause;
        boolean isClosingChatOnDestroy;
        boolean chatLoad = false;
        Toolbar tb;
        int mainChatLayoutContainer;

    /**
     * Here we should setup the chat listeners and initialize the most important methods
     * @param savedInstanceState, Bundle with default value.
     */
    @RequiresApi(api = Build.VERSION_CODES.O)
    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        //The main view for the chat
        setContentView(R.layout.activity_message_list);

        //Initialize important values
        initAllVars();

        //Helps to init the Emoji compatibility
        initEmojis();

        //Sets the toolbar where the close chat action is.
        setActionBar(tb);

        //Start the chat callbacks
        chatListening();

        //Setups the send message click listener
        submitButton.setOnClickListener(view -> sendMsgChat());

        //Important for the view of messages appears
        mMessageRecycler.setLayoutManager(new LinearLayoutManager(mActivity));
    }


    /**
     * Initialize most important variables for the activity
     */
    private void initAllVars() {
        mActivity = ChatActivity.this;
        mainChatLayoutContainer = R.id.allContainer;
        rootView = findViewById(mainChatLayoutContainer);
        textFieldChat = findViewById(R.id.edittext_chatbox);
        emojiImageView = findViewById(R.id.emoji_btn);
        submitButton = findViewById(R.id.submit_btn);
        textView = findViewById(R.id.text_message_body);
        tb = findViewById(R.id.toolbar);
        mMessageRecycler = findViewById(R.id.reyclerview_message_list);
        welcomeContainer = findViewById(R.id.welcomeText);
        isClosingChatOnPause = false;
        isClosingChatOnDestroy = false;
        chatFunctions = (PengiFunctions) getIntent().getSerializableExtra("chatFunctions");
        messageList = chatFunctions.getChatMessages();
    }


    /**
     * Helps to initialize Emoji compatibility
     */
    @RequiresApi(api = Build.VERSION_CODES.O)
    private void initEmojis() {
        UtilsForApp.initEmojiCompat(mActivity);
        UtilsForApp.initEmojiIcons(mActivity, rootView, textFieldChat, emojiImageView);
    }


    /**
     * Helps to notify about main chat callback events. When chat loads, on incoming/outgoing message,
     * on chat is hold, when a transfer start, when an agent is found, when the connection is closed and
     * the connection is lost.
     */
    void chatListening(){
        chatFunctions.observeChat(new ChatActionsCallback() {

            /**
             * Notifies when the chat thread starts
             * @param welcomeMessage String, Welcome message from Pengi administrator
             * @param headMessage String, Head message managed from Pengi administrator
             */
            @Override
            public void onChatLoad(String welcomeMessage, String headMessage) {
                setInitialMessages(headMessage, welcomeMessage);
                chatLoad = true;
            }

            /**
             * Notifies when a message is added to the message list
             */
            @Override
            public void onMessageReceived() {
                synchronizeMessage();
            }

            /**
             * Notifies when agent put on hold or hold off the chat
             *
             * @param msg String, may contains 2 values holdStatusOn or holdStatusOff
             * @param holdConfigMessage String, Hold message managed from Pengi administrator
             */
            @Override
            public void onHold(String msg, String holdConfigMessage) {
                onHoldSwitch(msg,holdConfigMessage);
            }

            /**
             * Notifies when the agent starts a transfer to another agent
             */
            @Override
            public void turnOnProgress() {
                UtilsForApp.openPopUpWindow(mActivity, "Transferring in progress", mainChatLayoutContainer,false, false);
                chatLoad = false;
            }

            /**
             * Notifies when a new agents is found after start the transfer
             */
            @Override
            public void newUserAgentFound() {
                clearChat();
                UtilsForApp.closePopUpWindow();
            }

            /**
             * notifies when the user client or agent close the chat.
             * @param disconnectMessage String, this is the on close connection message managed from Pengi administrator.
             */
            @Override
            public void onCloseConnection(String disconnectMessage) {
                UtilsForApp.openPopUpWindow(mActivity, disconnectMessage, mainChatLayoutContainer, true,false);
                chatLoad = false;
            }

            /**
             * Notifies when the connection fail, maybe because the agent lost internet connection or something like that.
             * @param connectionFailMessage String, this is the on connection fail message managed from Pengi administrator.
             */
            @Override
            public void onConnectionFail(String connectionFailMessage) {
                UtilsForApp.openPopUpWindow(mActivity, connectionFailMessage, mainChatLayoutContainer, true,false);
                chatLoad = false;
            }
        });
    }


    /**
     * Helps to switch the behavior of the chat on Hold events
     *
     * @param msg String contains the two possible values to hold or not the chat.
     * @param holdConfigMessage String contains the hold On message.
     */
    void onHoldSwitch(String msg, String holdConfigMessage){
        switch (msg){
            case "holdStatusOn" :
                hold(true, holdConfigMessage);
                break;
            case  "holdStatusOff":
                hold(false, holdConfigMessage);
                break;
        }
    }


    /**
     * Helps to setup the hold On and hold Off events.
     * @param holdNow
     * @param holdMessage
     */
    void hold(boolean holdNow, String holdMessage){
        if(holdNow){
            hold=true;
            UtilsForApp.openPopUpWindow(mActivity,holdMessage, mainChatLayoutContainer,false, false);
        }else{
            hold=false;
            UtilsForApp.closePopUpWindow();
        }
    }


    /**
     * Helps to setup the initial messages to be used.
     *
     * @param headMessage String with the head message from default Pengi administrator messages.
     * @param welcomeMessage String with the welcome message from default Pengi administrator messages.
     */
    public void setInitialMessages(String headMessage, String welcomeMessage ){
        setTitle(headMessage);
        welcomeContainer.setText(welcomeMessage);
    }


    /**
     * Helps to show correctly the new messages on recycler view.
     */
    public void synchronizeMessage(){
        /*
        Remember to instantiate a RecyclerView and a MessageListAdapter with a list of messages.
        */
        mMessageAdapter = new MessageListAdapter(messageList);
        mMessageRecycler.scrollToPosition(messageList.size() - 1);
        mMessageRecycler.setAdapter(mMessageAdapter);
    }


    /**
     * Helps to clean the message list in necessary case.
     */
    private static void clearChat() {
        if(chatFunctions.clearMessageList(messageList)){
            mMessageAdapter.notifyDataSetChanged(); //let your adapter know about the changes and reload view.
        }
    }


    /**
     * Helps to close the chat session, is like you exit from the chat.
     */
    public static void closeChat(){
        clearChat();
        chatFunctions.closeChat();
    }


    /**
     * Helps to validate that the message is not empty and sends the message.
     */
    public void sendMsgChat(){
        if(!textFieldChat.getText().toString().isEmpty()){
            chatFunctions.send(textFieldChat.getText().toString());
            textFieldChat.setText("");
        }
    }


    /**
     * Helps to install the toolbar
     *
     * @param menu the xml menu
     * @return true.
     */
    @RequiresApi(api = Build.VERSION_CODES.LOLLIPOP)
    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        tb.inflateMenu(R.menu.chatmenu);
        tb.setOnMenuItemClickListener(this::onOptionsItemSelected);
        return true;
    }


    /**
     * Helps to define the action of the menu items.
     *
     * @param item the MenuItem
     * @return true or default setting
     */
    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        switch (item.getItemId()) {
            case R.id.close_chat:
                UtilsForApp.openPopUpWindow(mActivity,"Are you sure that you want to close this chat session?",mainChatLayoutContainer,true,true);
                return true;

            default:
                return super.onOptionsItemSelected(item);
        }
    }


    /**
     * Notifies when the back button is pressed and helps in the chat process, if you want to close or if you are hold on.
     */
    @Override
    public void onBackPressed() {
        if(hold){
            Toast.makeText(getApplicationContext(), "Please wait!", Toast.LENGTH_SHORT).show();
        }else{
            UtilsForApp.openPopUpWindow(mActivity, "Do you want to close this chat session?", mainChatLayoutContainer,true,true);
        }
    }


    /**
     * Helps to unset the timer to kill the session when the user resume the chat.
     */
    @Override
    protected void onResume() {
        super.onResume();

        //if the chat has already loaded unset the kill conversation timer and the counter stops.
        if(chatLoad){
            chatFunctions.setTimerToKillConversation(false);
        }
    }


    /**
     * Helps to close the chat session when detects that the user wants to exit from the chat activity.
     */
    @Override
    protected void onPause() {
        super.onPause();
        if(isFinishing()){
            //Flag to help to know when the user wants to close the chat
            isClosingChatOnPause = true;
            closeChat();
        }else{
            isClosingChatOnPause = false;
        }
    }


    /**
     * Helps to set the timer to kill the session when the user put on stop or minimize the app,
     * that will make the agent wait, very bad idea for the business, so the timer will start so on.
     */
    @Override
    protected void onStop() {
        super.onStop();

        if(!isFinishing()){
            //if the chat has already loaded set the kill conversation timer and the counter start
            if(chatLoad){
                chatFunctions.setTimerToKillConversation(true);
            }
        }
    }


    /**
     * Helps to know when the chat activity will be closed and kill the socket and close the chat.
     */
    @Override
    protected void onDestroy() {
        if(isFinishing()){
            isClosingChatOnDestroy = true;
            if(!isClosingChatOnPause){closeChat();}
        }else{
            isClosingChatOnDestroy = false;
        }
        super.onDestroy();
    }

    }

**Note that you should implement all previous methods and every step to your chat may to work, if you are having errors please ignore them until the end**

## 7 Prepare your MessageListAdapter.java 

**Creating an Adapter for the RecyclerView**

Populate the RecyclerView with the above XML items by creating an adapter that extends RecyclerView.Adapter. This adapter will accomplish three things:

1. Store a list of messages
2. Determine whether a message is sent or received
3. Inflate the appropriate layout within RecyclerView.

But before venturing any further, we need a list of messages!

Engineering a backend for real-time messaging is managed by SDK modules. 

Now, let's create an adapter and name it MessageListAdapter. It will hold a List of Messages that will be displayed within a RecyclerView.

### 7.1 The imports:

    import android.support.v7.widget.RecyclerView;
    import android.view.LayoutInflater;
    import android.view.View;
    import android.view.ViewGroup;
    import java.util.List;
    import co.chatsdk.chat.Message;

    /*Make sure you are importing "R" from your application package*/
    import co.keos.exampleapp.R;

### 7.2 The class should be like this:


    /**
     * This class helps with the chat messages and place these where correspond according the
     * view and the holder.
     */
    public class MessageListAdapter extends RecyclerView.Adapter {
        private static final String TAG = "MessageListAdapter";
        private static final int VIEW_TYPE_MESSAGE_SENT = 1;
        private static final int VIEW_TYPE_MESSAGE_RECEIVED = 2;

        private List<Message> mMessageList;

    /**
     * Class constructor. sets the messages list
     * @param messageList List<Message> with the messages
     */
    MessageListAdapter(List<Message> messageList) {
        mMessageList = messageList;
    }

    /**
     * Get the total of messages
     * @return int message quantity
     */
    @Override
    public int getItemCount() {
        return mMessageList.size();
    }

    /**
     * Determines the appropriate ViewType according to the sender of the message.
     *
     * @param position int, the item position number
     * @return int with the kind of message
     */
    @Override
    public int getItemViewType(int position) {
        Message message = mMessageList.get(position);
        if (message.getChannelChat().equals("cliente")) {
            // If the current user is the sender of the message
            return VIEW_TYPE_MESSAGE_SENT;
        } else {
            // If some other user sent the message
            return VIEW_TYPE_MESSAGE_RECEIVED;
        }
    }

    /**
     * Inflates the appropriate layout according to the ViewType.
     *
     * @param parent ViewGroup parent view with default value.
     * @param viewType int with the kind of view defined.
     * @return the agreed MessegeHolder (Sent or Received).
     */
    @Override
    public RecyclerView.ViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        View view;
        if (viewType == VIEW_TYPE_MESSAGE_SENT) {
            view = LayoutInflater.from(parent.getContext())
                    .inflate(R.layout.item_message_sent, parent, false);
            return new SentMessageHolder(view);
        } else if (viewType == VIEW_TYPE_MESSAGE_RECEIVED) {
            view = LayoutInflater.from(parent.getContext())
                    .inflate(R.layout.item_message_received, parent, false);
            return new ReceivedMessageHolder(view);
        }
        return null;
    }

    /**
     * Passes the message object to a ViewHolder so that 1the contents can be bound to UI.
     *
     * @param holder of type RecyclerView.ViewHolder with the holder
     * @param position int, to be used for the message position.
     */
    @Override
    public void onBindViewHolder(RecyclerView.ViewHolder holder, int position) {
        Message message = mMessageList.get(position);
        switch (holder.getItemViewType()) {
            case VIEW_TYPE_MESSAGE_SENT:
                ((SentMessageHolder) holder).bind(message);
                break;
            case VIEW_TYPE_MESSAGE_RECEIVED:
                ((ReceivedMessageHolder) holder).bind(message);
        }
    }

    }



By default, an adapter requires at least one `RecyclerView.ViewHolder`. It is a layout that can be inflated and bound by the objects it holds. In our case, two ViewHolders are needed:

1. SentMessageHolder to hold messages that "I" sent
2. ReceivedMessageHolder to hold messages that “I” have received from others

We'll write these to be private inner classes of MessageListAdapter.

Each ViewHolder holds member views that can be bound to particular information contained in a message. For example, TextView messageText binds to a message’s content, while nameText binds to the name of a message’s sender.

We implement a bind(object) method within the ViewHolder class. This gives view binding to the ViewHolder class rather than to onBindViewHolder. It therefore produces cleaner code amidst multiple ViewHolders and ViewTypes. It also allows us to add easily OnClickListeners, if necessary.

## 8 Prepare your Messages Holders
### 8.1 Edit your "**ReceivedMessageHolder.java**"

**Paste the imports**

    import android.support.v7.widget.RecyclerView;
    import android.view.View;
    import android.widget.TextView;
    import co.chatsdk.chat.Message;

    /*Make sure you are importing "R" from your correct package */
    import co.keos.exampleapp.R;

**Your class should looks like this **

    /**
     * The class helps to set the values of the message objects to according view, in this case the received messages.
     */
    class ReceivedMessageHolder extends RecyclerView.ViewHolder {
        private static final String TAG ="ReceivedMessageHolder";
        private TextView messageText, timeText, nameText;

        /**
         * Sets the views
         * @param itemView the xml layout for the received message
         */
        ReceivedMessageHolder(View itemView) {
            super(itemView);
            messageText = itemView.findViewById(R.id.text_message_body);
            timeText = itemView.findViewById(R.id.text_message_time);
            nameText = itemView.findViewById(R.id.text_message_name);
        }

        /**
         * Set the values time, name and message to according views
         * @param message Message with the message object
         */
        void bind(Message message) {
            //Sets the message text to according view.
            messageText.setText(message.getMessageChat());

            // Format the stored timestamp into a readable String using method.
            timeText.setText(message.getTimeChat());

            //Sets the name of the sender
            nameText.setText(message.getNameChat());
        }
    }

### 8.2 Edit your "**SentMessageHolder.java**"

SentMessageHolder will be identical except that it will not have nameText and profileImage.

Once you complete ViewHolder, turn back to the adapter and override the necessary methods to

1. Obtain a message from MessageList
2. Determine whether it is a sent message or a received message
3. Inflate the appropriate layout for the ViewHolder
4. Pass the message to the ViewHolder for binding

Implementing this process is standard for most types of adapters, and pretty self-explanatory; therefore, we'll show the code for the full adapter without further explanation.


**Paste the imports**

    import android.support.v7.widget.RecyclerView;
    import android.view.View;
    import android.widget.TextView;
    import co.chatsdk.chat.Message;

    /*Make sure you are importing "R" from your correct package */
    import co.keos.exampleapp.R;

**Your class should looks like this **

    /**
     * The class helps to set the values of the message objects to according view, in this case the sent messages.
     */
    class SentMessageHolder extends RecyclerView.ViewHolder {
        private static final String TAG ="SentMessageHolder";
        private TextView messageText, timeText;

        /**
         * Sets the views
         * @param itemView the xml layout for the sent message.
         */
        SentMessageHolder(View itemView) {
            super(itemView);
            messageText = itemView.findViewById(R.id.text_message_body);
            timeText = itemView.findViewById(R.id.text_message_time);
        }

        /**
         * //Set the values of the time and the message to according views
         * @param message Message with the message object
         */
        void bind(Message message) {
            //Sets the message
            messageText.setText(message.getMessageChat());

            // Format the stored timestamp into a readable String using method.
            timeText.setText(message.getTimeChat());
        }
    }

## 9 Prepare UtilsForApp.java to improve the user experience and keep the order

### 9.1 **Imports first**

    import android.annotation.SuppressLint;
    import android.app.Activity;
    import android.app.TaskStackBuilder;
    import android.content.Intent;
    import android.os.Build;
    import android.support.annotation.Nullable;
    import android.support.annotation.RequiresApi;
    import android.support.text.emoji.EmojiCompat;
    import android.support.text.emoji.bundled.BundledEmojiCompatConfig;
    import android.support.v4.app.NavUtils;
    import android.util.Log;
    import android.view.Gravity;
    import android.view.LayoutInflater;
    import android.view.View;
    import android.view.ViewGroup;
    import android.widget.Button;
    import android.widget.ImageView;
    import android.widget.PopupWindow;
    import android.widget.TextView;

    /*Make sure you import "R" from your application package*/
    import co.keos.exampleapp.R;

    import hani.momanii.supernova_emoji_library.Actions.EmojIconActions;
    import hani.momanii.supernova_emoji_library.Helper.EmojiconEditText;
    import static android.content.Context.LAYOUT_INFLATER_SERVICE;

### 9.2 **The class should looks like this:**

    /**
     * This class helps with utilities methods to improve the user experience and order the source code
     * of the main app.
     */
    public class UtilsForApp{
        private static final String TAG = "UtilsForApp";
        private static PopupWindow mPopupWindow;
        private static Button closeButton;
        private static Activity activity;
        private static Button continueChatButton;


        /**
         * Setups the popup main config.
         *
         * @param context of type Activity, contains the activity where the popUp will be.
         * @param toShowOn of type ConstraintLayout in this case. This is the layout where the popUp
         *                 will be or the rootComponent.
         * @param popUpMessage String with the message that you want to show in the TextView of the PopUp.
         */
        private static void setUpPopUpConfig(Activity context, int toShowOn, String popUpMessage){
            activity = context;
            // Get the widgets reference from XML layout
            View layoutChat = activity.findViewById(toShowOn);

            // Initialize a new instance of LayoutInflater service
            LayoutInflater inflater = (LayoutInflater) activity.getSystemService(LAYOUT_INFLATER_SERVICE);

            // Inflate the custom layout/view
            View customView = inflater.inflate(R.layout.popup_window, null);

            // Initialize a new instance of popup window
            mPopupWindow = new PopupWindow(
                customView,
                ViewGroup.LayoutParams.MATCH_PARENT,
                ViewGroup.LayoutParams.MATCH_PARENT
            );

            // Set an elevation value for popup window
            // Call requires API level 21
            if(Build.VERSION.SDK_INT>=21){
                mPopupWindow.setElevation(5.0f);
            }

            // Get a reference for the custom view close button
            closeButton = customView.findViewById(R.id.ib_close);
            continueChatButton = customView.findViewById(R.id.continuarButton);

            // Finally, show the popup window at the center location of root relative layout
            mPopupWindow.showAtLocation(layoutChat, Gravity.CENTER,0,0);
            TextView textViewPopUp = customView.findViewById(R.id.tv);
            textViewPopUp.setText(popUpMessage);

        }


        /**
         * Setups the close popUp button visibility and click listener.
         * @param navigateUp boolean, if true the user returns to the previous activity.
         */
        private static void setUpClosePopUpButton(boolean navigateUp){
            closeButton.setVisibility(View.VISIBLE);
            closeButton.setOnClickListener(view -> {
                closePopUpWindow();
                if(navigateUp){navigateUp(activity);}

            });
        }


        /**
         * Setups the continue button for PopUp and sets the click listener
         */
        private static void setContinuePopUpButton(){
            continueChatButton.setVisibility(View.VISIBLE);
            continueChatButton.setOnClickListener(v -> closePopUpWindow());
        }


        /**
         * This method helps in the open pop up event, install the popUp and sets if an exit button is
         * placed or not. This method is used in the mainActivity for standard messages and notifications.
         *
         * @param context The activity where the popUp will be shown.
         * @param popUpMessage The string message for the user.
         * @param toShowOn The layout component or root view.
         * @param showExitButton boolean, if true the close button is installed.
         */
        public static void openPopUpWindow(Activity context, String popUpMessage, int toShowOn, boolean showExitButton){
            setUpPopUpConfig(context,toShowOn,popUpMessage);
            if(showExitButton){
                setUpClosePopUpButton(false);
            }
        }

        /**
         * This method helps in the open pop up event, install the popUp and sets if an exit button is
         * placed or not and if we want to show the continue button-. This method is used when the chat is
         * in progress to show some default system messages.
         *
         * @param context The Actvity context where the popUp will be.
         * @param popUpMessage the string message to show
         * @param toShowOn int, The layout root component.
         * @param navigateUp boolean, if the user came back to previous activity or not. Used when the
         *                   chat is closed
         * @param isCloseChatAction boolean, if the user wants to close the chat.
         */
        public static void openPopUpWindow(Activity context, String popUpMessage, int toShowOn, boolean navigateUp, boolean isCloseChatAction){
            setUpPopUpConfig(context,toShowOn, popUpMessage);
            if(isCloseChatAction){
                setContinuePopUpButton();
            }
            if(navigateUp){
                setUpClosePopUpButton(true);
            }
        }

        /**
         * Close the popUp component using mPopupWindow.
         */
        public static void closePopUpWindow(){
            mPopupWindow.dismiss();
        }

        /**
         * Method used to come back to previous activity
         * @param context Activity, the previous activity to go.
         */
        private static void navigateUp(Activity context) {
            final Intent upIntent = NavUtils.getParentActivityIntent(context);
            if (NavUtils.shouldUpRecreateTask(context, upIntent) || context.isTaskRoot()) {
                TaskStackBuilder.create(context).addNextIntentWithParentStack(upIntent).startActivities();
            } else {
                NavUtils.navigateUpTo(context, upIntent);
            }
        }

        /**
         * Init the Emoji compatibility
         * @param context the Activity context. Should be the main chat activity
         */
        @RequiresApi(api = Build.VERSION_CODES.O)
        public static void initEmojiCompat(Activity context) {
            final EmojiCompat.Config config;
            config = new BundledEmojiCompatConfig(context);
            config.setReplaceAll(true)
                .registerInitCallback(new EmojiCompat.InitCallback() {
                    @Override
                    public void onInitialized() {
                        Log.e("appflow", "EmojiCompat onInitialized::" + TAG);
                    }

                    @Override
                    public void onFailed(@Nullable Throwable throwable) {
                        Log.e("appflow", "EmojiCompat onFailed:: " + throwable + " " + TAG);
                    }
                });
            EmojiCompat.init(config);
        }

        /**
         * Setups the functionality to get more icons and improve the user experience for that.
         *
         * @param context The Activity context. Should be the main chat activity.
         * @param rootView The Layout component root view.
         * @param textFieldChat the TextView of type EmojiconEditText from the library Emojicon.
         * @param emojiImageView ImageView that will be working like button to show the icons panel.
         */
        @SuppressLint("ClickableViewAccessibility")
        public static void initEmojiIcons(Activity context, View rootView, EmojiconEditText textFieldChat, ImageView emojiImageView){
            EmojIconActions emojIcon;
            emojIcon = new EmojIconActions(context, rootView, textFieldChat, emojiImageView);
            emojIcon.setIconsIds(R.drawable.ic_action_keyboard, R.drawable.smiley);
            emojIcon.setKeyboardListener(new EmojIconActions.KeyboardListener() {
                @Override
                public void onKeyboardOpen() {}

                @Override
                public void onKeyboardClose() {}
            });

            emojiImageView.setOnTouchListener((view, motionEvent) -> {
                // Open and show the SuperNova-Emoji keyboard.
                emojIcon.ShowEmojIcon();
                return false;
            });
            emojiImageView.setOnClickListener(view -> emojIcon.ShowEmojIcon());

        }

    }


## 10 Prepare your MainActivity.java

### 10.1 **The imports first**

    import android.app.Activity;
    import android.content.Context;
    import android.content.Intent;
    import android.support.v7.app.AppCompatActivity;
    import android.os.Bundle;
    import android.util.Log;
    import android.view.View;
    import android.widget.Button;
    import android.widget.Toast;
    import co.chatsdk.core.error.ChatSDKException;
    import co.chatsdk.core.session.ChatSDK;
    import co.chatsdk.core.session.Configuration;
    import co.chatsdk.firebase.FirebaseNetworkAdapter;
    import co.chatsdk.firebase.generalfunc.PengiAgentAvailableCallback;
    import co.chatsdk.firebase.generalfunc.PengiAuthCallback;
    import co.chatsdk.firebase.generalfunc.PengiFunctions;
    /*Make sure to import from your correct application package*/
    import co.keos.exampleapp.chat.ChatActivity;
    import co.keos.exampleapp.chat.UtilsForApp;


### 10.2 Your MainActivity should extends from AppCompatActivity or Activity

### 10.3 Declare these variables in your MainActivity
    
    //Used by PengiChatSDK
    public static final String TAG = "MainActivity";
    Button chatButton;
    Context context;
    Activity activity;
    PengiFunctions pengiChatAuthorization;
    Configuration.Builder config;
    Intent intentChatActivity;
    int mainLayout;
    //END-Used by PengiChatSDK

### 10.4 At your onCreate method paste this:

    //sdk init vars
    initMainVars();

### 10.5 If you did already override these methods only paste the according code and new methods too, make sure that nothing is missing:

    /**
     * Init the main vars  SDK initialize
     */
    private void initMainVars() {
        //We should to initialize these variables to be used by SDK
        chatButton = findViewById(R.id.chatButton);
        context = getApplicationContext();
        activity = MainActivity.this;
        mainLayout = R.id.mainConstraintLayout;
    }

    /**
     * Helps to setup all the articulations of the chatSdk.
     */
    public void chatSdk(){
        setSdkConfig();
        initializeChatSdk();
        initChatFunctions();
        onChatButtonClickResult();
    }

    /**
     * Here most to call to the resumeConnection method and the main setup chatSDK method. This will
     * helps to install the ChatSdk main configuration and helps with the authentication.
     */
    @Override
    protected void onResume(){
        super.onResume();
        PengiFunctions.resumeConnection();
        chatSdk();
    }

    /**
     * Here we should intent to close any opened chat session when the app is finishing.
     */
    @Override
    protected void onDestroy() {
        if(isFinishing()) ChatActivity.closeChat();
        super.onDestroy();
    }

    /**
     * Sets authentication values and some chatSDK configuration settings.
     */
    public void setSdkConfig(){
        //We should instance the Configuration class and start the Builder.
        config = new Configuration.Builder(context);

        //Authentication token provided by Keos or from the Pengi administrator panel.
        config.setAuthToken("$2y$10$bpc10IKwgmxP0uzze5D75u2VwVl/ZDVY5f7Mj/Z0Q0OVGJ2hmYG8O");

        //App id
        config.setOriginApp("co.keos.myapplication");

        //Clients name, this will appears in the agents graphic interface. Optional param
        config.setNameUser("Juan");

        //Clients email, this will appears in the agents graphic interface. Optional param
        config.setUserEmail("juancardenas@keos.co");

        //Clients ubication. Optional param
        config.setLocation("Popayán");

        //Time in seconds to close the chat session when the user stops the chat or kill the app. Optional param
        config.setTimeToKillChat(30); //Default value is 60
    }

    /**
     * Helps to initialize the Chat SDK with the main configuration parameters.
     * Important to make the firebase connection.
     */
    public void initializeChatSdk(){
        try {
            ChatSDK.initialize(config.build(), null, new FirebaseNetworkAdapter());
        }catch (ChatSDKException e) {
            Log.e("Error", "initializeChatSdk ChatSDKException:" + TAG + " " + e);
        }
    }

    /**
     * This method helps to notify developers through some callbacks about main authentication and
     * ChatSdk initialization
     */
    public void initChatFunctions(){
        pengiChatAuthorization = new PengiFunctions(ChatSDK.config().nameUser, ChatSDK.config().userEmail, ChatSDK.config().location, ChatSDK.config().authToken, ChatSDK.config().originApp, context, new PengiAuthCallback() {
            @Override
            public void onAuthenticationSuccess(){
                chatButton.setVisibility(View.VISIBLE);
            }

            @Override
            public void onAuthenticationFail(){
                chatButton.setVisibility(View.GONE);
            }

            @Override
            public void onCallFailure(){
                chatButton.setVisibility(View.GONE);
            }
        });
    }

    /**
     * This method helps to notify developers through some callbacks about the possible events when the client clicks the chat Button.
     */
    void onChatButtonClickResult(){
        chatButton.setOnClickListener(view -> pengiChatAuthorization.searchForAgents(new PengiAgentAvailableCallback() {

            /**
             * Notifies when the task of search an agent is initiated.
             */
            @Override
            public void onSearchAgent() {
                Toast.makeText(context, "Searching for agents...", Toast.LENGTH_SHORT).show();
                setChatButtonOnClickConfig(false, "Searching for agents");
            }

            /**
             * Notifies when an agent is found available.
             */
            @Override
            public void onAgentAvailable() {
                Toast.makeText(context, "An agent is available", Toast.LENGTH_SHORT).show();
                setChatButtonOnClickConfig(false, "Chat online");
                goToChat();
            }

            /**
             * Notifies when there is no agents available
             */
            @Override
            public void noAgentsAvailable() {
                setChatButtonOnClickConfig(true, "Chat online");
                UtilsForApp.openPopUpWindow(activity,"There is no agents available, please try again...", mainLayout,true);
                Toast.makeText(context, "Our agents are busy", Toast.LENGTH_LONG).show();
            }

            /**
             * Notifies when the api call fails
             */
            @Override
            public void onCallFailure() {
                Toast.makeText(context, "This request fail, please try again...", Toast.LENGTH_LONG).show();
                setChatButtonOnClickConfig(true, "Chat online");
            }

            /**
             * Notifies when is not a workday and shows a default message provided from Pengi administrator panel
             * @param messageSchedule String with the not available on time message.
             */
            @Override
            public void onUnavailableSchedule(String messageSchedule) {
                UtilsForApp.openPopUpWindow(activity, messageSchedule, mainLayout,true);
                chatSdk();
            }

        }));
    }

    /**
     * Setups the chat button status and text message when is called.
     * @param buttonEnabled boolean, if the button will be enable or not
     * @param textForButton String with the text to show.
     */
    public void setChatButtonOnClickConfig(boolean buttonEnabled, String textForButton) {
        chatButton.setEnabled(buttonEnabled);
        chatButton.setText(textForButton);
    }

    /**
     * Makes the intent to go to the chat activity (Where the main chat activity will be)
     */
    public void goToChat(){
        intentChatActivity = new Intent(context, ChatActivity.class);
        intentChatActivity.putExtra("chatFunctions", pengiChatAuthorization);
        startActivity(intentChatActivity);
    }

***

**Finally your class should looks like this:**

    package co.keos.exampleapp;

    import android.app.Activity;
    import android.content.Context;
    import android.content.Intent;
    import android.support.v7.app.AppCompatActivity;
    import android.os.Bundle;
    import android.util.Log;
    import android.view.View;
    import android.widget.Button;
    import android.widget.Toast;

    import co.chatsdk.core.error.ChatSDKException;
    import co.chatsdk.core.session.ChatSDK;
    import co.chatsdk.core.session.Configuration;
    import co.chatsdk.firebase.FirebaseNetworkAdapter;
    import co.chatsdk.firebase.generalfunc.PengiAgentAvailableCallback;
    import co.chatsdk.firebase.generalfunc.PengiAuthCallback;
    import co.chatsdk.firebase.generalfunc.PengiFunctions;

    /*Make sure that you import these from your application package*/
    import co.keos.exampleapp.chat.ChatActivity;
    import co.keos.exampleapp.chat.UtilsForApp;

    public class MainActivity extends AppCompatActivity {

    //Used by PengiChatSDK
    public static final String TAG = "MainActivity";
    Button chatButton;
    Context context;
    Activity activity;
    PengiFunctions pengiChatAuthorization;
    Configuration.Builder config;
    Intent intentChatActivity;
    int mainLayout;
    //END-Used by PengiChatSDK

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        //sdk init vars
        initMainVars();
    }


    /**
     * Init the main vars  SDK initialize
     */
    private void initMainVars() {
        //We should to initialize these variables to be used by SDK
        chatButton = findViewById(R.id.chatButton);
        context = getApplicationContext();
        activity = MainActivity.this;
        mainLayout = R.id.mainConstraintLayout;
    }

    /**
     * Helps to setup all the articulations of the chatSdk.
     */
    public void chatSdk(){
        setSdkConfig();
        initializeChatSdk();
        initChatFunctions();
        onChatButtonClickResult();
    }

    /**
     * Here most to call to the resumeConnection method and the main setup chatSDK method. This will
     * helps to install the ChatSdk main configuration and helps with the authentication.
     */
    @Override
    protected void onResume(){
        super.onResume();
        PengiFunctions.resumeConnection();
        chatSdk();
    }

    /**
     * Here we should intent to close any opened chat session when the app is finishing.
     */
    @Override
    protected void onDestroy() {
        if(isFinishing()) ChatActivity.closeChat();
        super.onDestroy();
    }

    /**
     * Sets authentication values and some chatSDK configuration settings.
     */
    public void setSdkConfig(){
        //We should instance the Configuration class and start the Builder.
        config = new Configuration.Builder(context);

        //Authentication token provided by Keos or from the Pengi administrator panel.
        config.setAuthToken("$2y$10$bpc10IKwgmxP0uzze5D75u2VwVl/ZDVY5f7Mj/Z0Q0OVGJ2hmYG8O");

        //App id
        config.setOriginApp("co.keos.myapplication");

        //Clients name, this will appears in the agents graphic interface. Optional param
        config.setNameUser("Juan");

        //Clients email, this will appears in the agents graphic interface. Optional param
        config.setUserEmail("juancardenas@keos.co");

        //Clients ubication. Optional param
        config.setLocation("Popayán");

        //Time in seconds to close the chat session when the user stops the chat or kill the app. Optional param
        config.setTimeToKillChat(30); //Default value is 60
    }

    /**
     * Helps to initialize the Chat SDK with the main configuration parameters.
     * Important to make the firebase connection.
     */
    public void initializeChatSdk(){
        try {
            ChatSDK.initialize(config.build(), null, new FirebaseNetworkAdapter());
        }catch (ChatSDKException e) {
            Log.e("Error", "initializeChatSdk ChatSDKException:" + TAG + " " + e);
        }
    }

    /**
     * This method helps to notify developers through some callbacks about main authentication and
     * ChatSdk initialization
     */
    public void initChatFunctions(){
        pengiChatAuthorization = new PengiFunctions(ChatSDK.config().nameUser, ChatSDK.config().userEmail, ChatSDK.config().location, ChatSDK.config().authToken, ChatSDK.config().originApp, context, new PengiAuthCallback() {
            @Override
            public void onAuthenticationSuccess(){
                chatButton.setVisibility(View.VISIBLE);
            }

            @Override
            public void onAuthenticationFail(){
                chatButton.setVisibility(View.GONE);
            }

            @Override
            public void onCallFailure(){
                chatButton.setVisibility(View.GONE);
            }
        });
    }

    /**
     * This method helps to notify developers through some callbacks about the possible events when the client clicks the chat Button.
     */
    void onChatButtonClickResult(){
        chatButton.setOnClickListener(view -> pengiChatAuthorization.searchForAgents(new PengiAgentAvailableCallback() {

            /**
             * Notifies when the task of search an agent is initiated.
             */
            @Override
            public void onSearchAgent() {
                Toast.makeText(context, "Searching for agents...", Toast.LENGTH_SHORT).show();
                setChatButtonOnClickConfig(false, "Searching for agents");
            }

            /**
             * Notifies when an agent is found available.
             */
            @Override
            public void onAgentAvailable() {
                Toast.makeText(context, "An agent is available", Toast.LENGTH_SHORT).show();
                setChatButtonOnClickConfig(false, "Chat online");
                goToChat();
            }

            /**
             * Notifies when there is no agents available
             */
            @Override
            public void noAgentsAvailable() {
                setChatButtonOnClickConfig(true, "Chat online");
                UtilsForApp.openPopUpWindow(activity,"There is no agents available, please try again...", mainLayout,true);
                Toast.makeText(context, "Our agents are busy", Toast.LENGTH_LONG).show();
            }

            /**
             * Notifies when the api call fails
             */
            @Override
            public void onCallFailure() {
                Toast.makeText(context, "This request fail, please try again...", Toast.LENGTH_LONG).show();
                setChatButtonOnClickConfig(true, "Chat online");
            }

            /**
             * Notifies when is not a workday and shows a default message provided from Pengi administrator panel
             * @param messageSchedule String with the not available on time message.
             */
            @Override
            public void onUnavailableSchedule(String messageSchedule) {
                UtilsForApp.openPopUpWindow(activity, messageSchedule, mainLayout,true);
                chatSdk();
            }

        }));
    }

    /**
     * Setups the chat button status and text message when is called.
     * @param buttonEnabled boolean, if the button will be enable or not
     * @param textForButton String with the text to show.
     */
    public void setChatButtonOnClickConfig(boolean buttonEnabled, String textForButton) {
        chatButton.setEnabled(buttonEnabled);
        chatButton.setText(textForButton);
    }

    /**
     * Makes the intent to go to the chat activity (Where the main chat activity will be)
     */
    public void goToChat(){
        intentChatActivity = new Intent(context, ChatActivity.class);
        intentChatActivity.putExtra("chatFunctions", pengiChatAuthorization);
        startActivity(intentChatActivity);
    }



    }


## Finally edit the AndroidManifest.xml of your app

### Add uses permissions to your app for INTERNET:

`<uses-permission android:name="android.permission.INTERNET"/>`

### Add ChatActivity to your app flow

    <activity android:name=".chat.ChatActivity"
            android:configChanges="orientation"
            android:screenOrientation="portrait"
            android:parentActivityName=".MainActivity">
            <meta-data
                android:name="android.support.PARENT_ACTIVITY"
                android:value=".MainActivity"/>
    </activity>

***
**So your AndroidManifest.xml should looks like this example:**

Make sure that the package name is the correct, in my case is "co.keos.exampleapp" 

    <?xml version="1.0" encoding="utf-8"?>
    <manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="co.keos.exampleapp">
    <uses-permission android:name="android.permission.INTERNET"/>
    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <activity android:name=".chat.ChatActivity"
            android:configChanges="orientation"
            android:screenOrientation="portrait"
            android:parentActivityName=".MainActivity">
            <meta-data
                android:name="android.support.PARENT_ACTIVITY"
                android:value=".MainActivity"/>
        </activity>
    </application>

    </manifest>