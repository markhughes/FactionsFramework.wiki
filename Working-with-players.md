# Players

Players are quite easily obtained using the [FPlayers](https://github.com/MarkehMe/FactionsFramework/blob/master/framework/src/main/java/me/markeh/factionsframework/entities/FPlayers.java) class, which returns an [FPlayer](https://github.com/MarkehMe/FactionsFramework/blob/master/framework/src/main/java/me/markeh/factionsframework/entities/FPlayer.java) object.

You can see the [FPlayer interface](https://github.com/MarkehMe/FactionsFramework/blob/master/framework/src/main/java/me/markeh/factionsframework/entities/FPlayer.java) for a full list of methods you can use.

## Example

```java
Sender sender = asender;
String id = uuid.toString();

// From by sender
FPlayer player = FPlayers.getBySender(sender);

// Or by id
FPlayer player = FPlayers.getById(id);
```