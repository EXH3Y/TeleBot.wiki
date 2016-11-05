# How to use this library
Creating a simple telegram bot responding to text commands is quite easy using TeleBot!
Just start by creating a TeleBot object and register your actions to react to the corresponding commands:

## Since 0.1.0 (introduction of new datatypes)

**Main class:**
```java
TeleBot bot = new TeleBot("yourTokenHere");
bot.registerCommandAction("/test", new TestAction(bot));
bot.start();
```

**TestAction (implementing TelegramActionHandler):**
```java
private TeleBot bot;

public TestAction(TeleBot bot) {
  this.bot = bot;
}

@Override
public void onMessageReceive(TelegramMessage message) {
  
  try {
    bot.sendMessage(message.getChat().getId(), "Responding to 'test'");
  } catch (JSONException | UnirestException e) {
    // Catch the error
  }
}
```

## Before 0.1.0

**Main class:**
```java
TeleBot bot = new TeleBot("yourTokenHere");
bot.registerCommandAction("/test", new TestAction(bot));
bot.start();
```

**TestAction (implementing TelegramActionHandler):**
```java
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
```

# How TeleBot supports you
Now that you are able to implement a simple bot using TeleBot, you might want to take a look on some more cool features added by this library.

## TelegramMessage class
This object type is intended to make the handling of messages sent by the Telegram servers easier by replacing the plain JSONObject. A short example how to use the object type in the onMessageReceive method:
```java
@Override
public void onMessageReceive(TelegramMessage message) {   

try {
    bot.sendMessage(message.getChat().getId(), "Sent message: " + message.getText());
  } catch (JSONException | UnirestException e) {
    // Catch the error
  }
}
```