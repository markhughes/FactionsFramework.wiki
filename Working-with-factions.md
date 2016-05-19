# Factions 

Factions are also easily obtained, by using static method in the [Factions](https://github.com/MarkehMe/FactionsFramework/blob/master/framework/src/main/java/me/markeh/factionsframework/entities/Factions.java) class, which returns an [Faction](https://github.com/MarkehMe/FactionsFramework/blob/master/framework/src/main/java/me/markeh/factionsframework/entities/Faction.java) object.

You can see the [Faction interface](https://github.com/MarkehMe/FactionsFramework/blob/master/framework/src/main/java/me/markeh/factionsframework/entities/Faction.java) for a full list of methods you can use.

## Example

```java
// By faction id
Faction faction = Factions.getById(factionId);

// By faction name - requires passing universe to support universe-based servers 
Faction faction = Factions.getByName(string, universe); 

// By faction for an FPlayer 
Faction faction = Factions.getFor(fplayer);
```