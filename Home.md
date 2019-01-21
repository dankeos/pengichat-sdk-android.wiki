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

## 4 Prepare your app for the next
1. Create a new package called "**chat**" at your MainActivity.java level file package.
2. Inside your **chat package** create a new class file called "**ChatActivity.java**"
3. Inside your **chat package** create a new class file called "**MessageListAdapter.java**"
4. Inside your **chat package** create a new class file called "**ReceivedMessageHolder.java**"
5. Inside your **chat package** create a new class file called "**SentMessageHolder.java**"
6. Inside your **chat package** create a new class file called "**UtilsForApp.java**"

## 5 Build your chat sdk resources and user interface. Make this changes in app "res" folder (app/src/main/res). 
### 5.1 In your drawable folder:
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
Create a new file called "**activity_message_list.xml**" for the main chat activity layout and paste this:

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

***

Create a new file called "**item_message_received.xml**" for the received messages and paste this:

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

***

Create a new file called "**item_message_sent.xml**" for the sent messages and paste this:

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

Now you should create the "**popup_window.xml**" file and paste this:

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
In your "values/styles.xml" file paste this at the <resources><style> TAG:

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
     *
     * @author Daniel Durán Schütz. danielduran@keos.co
     * @version 1.0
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

**Note that you should implement all previous methods an this activity to your chat may to work**

## 7 Prepare your MessageListAdapter.java 
## 8 Prepare your Messages Holders
## 9 Prepare UtilsForApp.java to improve user experience and keep the order
## 10 Prepare your MainActivity.java
## 11 Some final changes ready to go