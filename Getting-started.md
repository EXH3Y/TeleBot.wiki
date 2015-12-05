# How to use this library
Creating a simple telegram bot responding to text commands is quite easy using TeleBot!
Just start by creating a TeleBot object and register your actions to react to the corresponding commands:

**Main class:**

    TeleBot bot = new TeleBot("yourTokenHere");
    bot.registerCommandAction("/test", new TestAction(bot));
    bot.start();

**TestAction (implementing TelegramActionHandler):**

    private TeleBot bot;

    public TestAction(TeleBot bot) {
      this.bot = bot;
    }
    
    @Override
    public void onCommandReceive(JSONObject responseObject) {
      
      try {
        bot.sendMessage(responseObject.getJSONObject("chat").getInt("id"), "Responding to 'test'");
      } catch (JSONException | UnirestException e) {
        // Catch the error
      }
    }