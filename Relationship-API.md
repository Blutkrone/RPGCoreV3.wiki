This is an article for developers, not for server creators. It is meant to explain how you can implement the friendly-hostile relationship within rpgcore for external plugins. This can be used by guilds, factions, clans, friends, parties etc.

This is used by certain skills to identify who to target and by mobs to know who to be aggressive towards.

## Code

```java
        AbstractCore.inst().getFriendlyRelation().addNewRelationCheck(new RelationshipCheck() {
            @Override
            public boolean isMatchingRelation(LivingEntity<?> asking, LivingEntity<?> target) {
                return true; // whether we have this relation.
            }
        });
```

You may also use getHostileRelation instead, note that there is a possibility of LivingEntity#getHandle#getHandle returning null but the getUuid method will never return null. Note that we only need to pass one check for the relationship to be archived.

Please beware that this method call is NOT cached, it should be as optimized as possible.

## Specific Information

The dependency name for RPGCore is "CraftRPGCore"

RPGCore only needs one check to pass for a relationship.

Minions (iE: All mobs that are summoned by another entity.) are not checking relationships themself, but defer it to their summoner. This works both ways, either argument passed will always be the highest parent (i.E the original summoner.) 

Default relationships include tag checks (used by mobs), we are friendly to ourself, we are hostile to everyone that isn't ourself.

When a target is friendly, it will not be hostile (this overrides any hostility check.)