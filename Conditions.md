# Conditions
Use the listed conditions the same way it is discribed on the [conditions manual of MythicMobs](http://mythicmobs.net/manual/doku.php/conditions/start#how_do_conditions_work)

### General Conditions:
>
* **\- biomefix{b=[single or array];action=[boolean]}**
    + checks the casters or targets biome
    + **example:** - biomefix{b=DESERT,PLAINS;action=true}
>
* **\- factionsflag{flag=[single or array];action=[boolean]}**
    + checks if the faction has a specific flag set or unset
    + **example:** - factionsflag{flag=firespread;action=false}
>
* **\- hastarget{action=[boolean]}**
    + checks if the caster has a target
    + **NOTE:** *This only works on the caster if you use it in a meta-skill like this* 
    `- skill{s=MySkill} @PIR/@Target/@Location` *it will throw an error!*
    + **example:** - hastarget{action=true}
>
* **\- inmobarena**
    + checks if the location is in a Mob Arena
    + Requires the [MobArena Plugin](https://www.spigotmc.org/resources/mobarena.34110/)
>
* **\- isstunned{action=[boolean]}**
    + checks if the caster or target is stunned
    + This works also as TargetConditions: keep in mind to set the right targeter.
    + **example:** - isstunned{action=true}
>
* **\- lastdamagecause{cause=[\[BuckitEntityDamageEvent\]](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html);damager=[\[BukkitEntityType\]](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html);action=[boolean]}**
    + checks the last damageevent on the caster or target(**Note:** target must be a MythicMob)
    + **example:** - lastdamagecause{cause=PROJECTILE,CONTACT;damager=PLAYER,CHICKEN;action=true}
>
* **\- mobsinradius{mobtypes=[single or array];a=[numeric];r=[numeric];action=[boolean]}**
    + checks the amount of mobs in a given area around the caster/target/location
    + **example:** - mobsinradius{mobtypes=InternalMobName1,InternalMobName2;a=5to10;r=20;action=TRUE}
>
* **\- wgdenyspawnflag{types=[\[BukkitEntityType\]](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html);action=[boolean]}**
    + checks if the region has denied the spawning of defined entities(usually used in randomspawns)
    + **example:** - wgdenyspawnflag{types=ZOMBIE,SKELETON;action=false}
>
* **\- wgstateflag{flag=[\[WorldGuardFlag\]](http://wiki.sk89q.com/wiki/WorldGuard/Regions/Flags#Flag_List);action=[boolean]}**
    + checks if the region has set the defined flag
    + **example:** - wgstateflag{flag=mob-spawning;action=false}

### Compare Conditions:
>
* **\- attackable{cause=[\[BuckitEntityDamageEvent\]](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html);action=boolean}**
    + checks if the target is attackable by the caster
    + **example:** - attackable{cause=PROJECTILE;action=false}