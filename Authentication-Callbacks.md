At the initChatFunctions() in MainActivity:

     /**
     * Notify when all is right in authentication process
     */
     public void onAuthenticationSuccess(){}

     /**
     * Notify when the authentication was not correct, maybe for token or for another
     * reason like the status can not be read.
     */
     public void onAuthenticationFail(){}

     /**
     * Notify when the endpoint request fail and is different to 200 code
     */
     public void onCallFailure(){}
       