```csharp
  public class LocalNotifications {
    public void postLocalNotification(string title, string text, int id) { ... }

    public void scheduleNotificationRepeating(Duration notifyAfter, Duration interval, string title, string text, int id) {
      ...
    }

    public void cancelAllNotifications() { ... }
  }
```

What is wrong with this class? All method names duplicate information. 

You have an object that is of a type `LocalNotifications`. Why duplicate the information that you are working with notifications and that they are local in `post**LocalNotification**`, `schedule**Notification**Repeating` and `cancelAll**Notifications**`? 

`post`, `scheduleRepeating` and `cancelAll` are shorter, more concise names that does not duplicate information, thus we don't have to do mental work to ignore pieces of information that are just reaffirming our knowledge.

This concept is related to [[DRY]] - don't repeat yourself, may it be code or information.