Here we explain some configuration parameters. 

At the MainActivity you will see the setSdkConfig() method with configuration params:
    
    //We should instance the Configuration class and start the Builder.
    config = new Configuration.Builder(context);

    //This is a mandatory field
    //Authentication token provided by Keos or downloaded from the Pengi administrator panel.
    config.setAuthToken("$2y$10$bpc10IKwgmxP0uzze5D75u2VwVl/ZDVY5f7Mj/Z0Q0OVGJ2hmYG8O"); //This token is for the demo account.

    //This is a mandatory field
    //App id. Place your app id here
    config.setOriginApp("co.keos.myapplication");

    //Clients name, this will appears in the agents graphic interface. Optional param
    config.setNameUser("Juan");
    //You can do something like this config.setNameUser(yourUserClientName); and make use of this feature

    //This is a mandatory field
    //Clients email, this will appears in the agents graphic interface. Optional param
    config.setUserEmail("juancardenas@keos.co");

    //Clients ubication. Optional param
    config.setLocation("Popayán");

    //Time in seconds to close the chat session when the user stops the chat or kill the app. Optional param
    config.setTimeToKillChat(30); //Default value is 60