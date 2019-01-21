Searching Agent callbacks

    /**
     * Notify when an agent is being searched
     */
    void onSearchAgent();


    /**
     * Notify when an agent is available
     */
    void onAgentAvailable();


    /**
     * Notify when there are no agents available
     */
    void noAgentsAvailable();


    /**
     * Notify when the call to the endpoint fail or something like that
     */
    void onCallFailure();


    /**
     * Notify if the chat is available in the schedule and calendar from Pengi administrator
     * @param messageSchedule String Not available on time message from Pengi administrator
     */
    void onUnavailableSchedule(String messageSchedule);