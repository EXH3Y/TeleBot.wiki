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
    public void onCommandReceive(int chatId, JSONObject responseObject) {
      
      try {
        bot.sendMessage(chatId, "Responding to 'test'");
      } catch (JSONException | UnirestException e) {
        // Catch the error
      }
    }

# How TeleBot supports you
Now that you are able to implement a simple bot using TeleBot, you might want to take a look on some more cool features added by this library.

## TelegramMessage class
This object type is intended to make the handling of messages sent by the Telegram servers easier by adding methods to request data from the JSONObject. A short example how to use the object type in an onCommandReceive method:

    @Override
    public void onCommandReceive(int chatId, JSONObject responseObject) {

      TelegramMessage message = new TelegramMessage(responseObject);      

      try {
        bot.sendMessage(chatId, "Sended message: " + message.getText());
      } catch (JSONException | UnirestException e) {
        // Catch the error
      }
    }