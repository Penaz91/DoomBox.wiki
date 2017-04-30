# Preface

Sadly the configuration file wasn't made with ease of configuration in mind, but with ease of coding, keys and values tend to be tied together strictly and their values might have a different meaning according to other values of the configuration.

# Sample configuration file

Check the [Sample Configuration Page](https://github.com/Penaz91/DoomBox/wiki/Sample-Configuration-File)

# Explaining the configuration file, bit by bit.

## The Basic World settings

    # DoomBox Configuration File
    #==================================
    # === Basic Settings ===
    #==================================
    world:
        # World where the box can be summoned
        name: "world"
        # Coordinates where to summon the cauldron, representing the box
        x: 0
        y: 10
        z: 0

This part defines where the DoomBox will be summoned, as well as where the **/summonbox** command can be used. In Other worlds, that command will not be available. The command can be executed by a CraftBook's CommandItem without issues.

## The Mob Settings

    mob_settings:
        glowingMobs: true
        # Enables the mob randomizer, just give the total number of mobs to summon, the other options are ignored
        # If disabled, the total mobs will be ignored
        # For now only true works
        randomizer: true
        totalmobs: 30

**Glowingmobs** makes use of the glowing property to allow players to better spot mobs that go around the arena, making it a bit less frustrating to get to the end sequence.

The **randomizer** option takes the number **totalmobs** and generates that number of mobs completely randomizing the type summoned.

### More Mob settings

        mobs:
            # Number of Zombies to summon
            Zombies: 10
            # Number of Skeletons to summon
            Skeletons: 10
            # [...]
            # Number of Vindicators to Summon
            Vindicators: 10

These settings are some of those settings that are context-dependent. If the mob randomizer is set to "true", then these numbers are ignored, unless they're zero; then that specific mob won't be summoned, even if the randomizer is enabled.
If the randomizer is set to "false", then that precise number of that mob type will be summoned, ignoring the "totalmobs" number saw earlier.

## Advanced Mob settings

This section allows to set armor and potion effects to the generated mobs

### Armor Settings

    armor_settings:
        # Enables the randomizer, so that all armors have enchants from 0 to the set number
        randomizer: true
        # Enables sets, so that the mobs will have full gold/diamond/... sets, instead of randomly generated armors
        sets: true
        armors:
            leather:
                # Gives the level of the protection enchantment (from 1 to 4)
                # Set to 0 to disable
                protection_all: 4
                # Gives the level of projectile protection enchantment (from 1 to 4)
                # Set to 0 to disable
                protection_projectile: 4
                # Gives the level of the fire protection enchantment (from 1 to 4)
                # Set to 0 to disable
                protection_fire: 1 
                # Gives the level of the blast protection enchantment (from 1 to 4)
                # Set to 0 to disable
                protection_explosions: 1
                # [...]

The **randomizer** option allows each armor piece to have a random enchant level, from 0 (enchant disabled) to the level set under the specific armor in the **armors** section.

The **sets** option makes it so mobs get full sets of armors, instead of just randomly mixed armor pieces, so if set to "true" mobs will have full leather/iron/diamond/gold armor sets, this doesn't include the weapon mobs have.

If the randomizer is disabled, all enchants will be set to the defined level.

### Weapons settings

    weapon_settings:
        #Enables the randomizer, giving each weapon an enchant between 0 and the set number
        randomizer: true
        weapons:
            swords:
                # Gives the weapon the sharpness enchantment 
                # Set to 0 to disable
                sharpness: 5
                # Gives the weapon the smite enchantment 
                # Set to 0 to disable
                smite: 5
                # Gives the bane of arthropods enchantment 
                # Set to 0 to disable
                BOA: 5
                # Gives the fire aspect enchantment 
                # Set to 0 to disable
                fire: 2
                # Gives the knockback enchantment 
                # Set to 0 to disable
                knockback: 2
                # [...]

In the same way as the randomizer worked for enchants in armors, here the **randomizer** option sets each armor piece to a random set of randomly leveled enchantments.

If the randomizer is disabled, all enchants will be set to the defined level.

### Potion effects

    potions:
        # Gives the mobs the strength potion effect (1 to 255)
        # Set to 0 to disable
        increase_damage: 1
        # Gives the mobs the resistance potion effect (1 to 255)
        # Set to 0 to disable
        resistance: 2
        # Gives the mobs the speed potion effect (1 to 255)
        # Set to 0 to disable
        speed: 1
        # Gives the mobs a health boost potion effect (1 to 255)
        # Set to 0 to disable
        health: 0

These options are set to give mobs special abilities, such as more speed or resistance or strength, via potion effects. Pretty self-explanatory

### Broadcast Messages

    messages:
        # Message to broadcast on box summoning
        # Leave "" to disable the message
        summon_message: "A DoomBox has been summoned! Run and prepare for the battle against the dark forces!"
        # Message to broadcast on box opening
        # Leave "" to disable the message
        open_message: "The DoomBox has been opened, join the battle and avert the corruption of our reality!"
        # Message to broadcast on the kill of all the summoned mobs
        # Leave "" to disable the message
        end_message: "The Dark Forces are retreating! Our reality is safe... For Now..."

This section defines what broadcasts should be shouted respectively on /summonbox, opening of the box and when all mobs are killed

## Boss Section

### General

    boss:
        enabled: true
        mythicmobs: false
        bosses:
        - SkeletalKnight
        - SkeletonKing
        summonchance: 50

This defines what the plugin should do when all mobs from the DoomBox are killed. If **enabled** is set to true, there will be a **summonchance** % chance of a boss spawning. If the **mythicmobs** option is set to true, the boss will be spawned via a /mm command, randomly chosen from the **bosses** list.

### Broadcasts

    messages:
        corrupted_end_message: "The Dark Forces are retreating! Our reality is safe... For Now...&ktext"
        corrupted_message1: "&cError"
        corrupted_message2: "&cEr&kr&r&cror"
        corrupted_message3: "&cEr&krr&r&cor"
        corrupted_message4: "&ktext&r&cE&ktext&r&cR&ktext&r&cR&ktext&r&cO&ktext&r&cR&ktext"
        boss_message: "&cThe End is Nigh!!!"
        end_message: "&aThe General of the Dark Force has been defeated! Congratulations!"

The idea here is to make it seem like something is "taking over the server", but the first 5 messages can be customized without issues without it being affected by other boss options.

The last 2 messages will be used only if the **mythicmobs** option is set to "false", so that a DoomBox's custom mob is generated.

### Custom Boss

    name: "General of the Dark Force"
    health: 4000

This section defines the name and health of the mob generated.

    effects:
        # Gives the mob the strength potion effect (1 to 255)
        # Set to 0 to disable
        increase_damage: 3
        # Gives the mob the resistance potion effect (1 to 255)
        # Set to 0 to disable
        resistance: 3
        # Gives the mob the speed potion effect (1 to 255)
        # Set to 0 to disable
        speed: 3

This part defines the potion effects that should be applied to the generated mob, similarly to what has been seen earlier

    anti-knockback: true
    chance: 10

This option is a bit particular, if the mob is hit there is a **chance** % chance that the mob will teleport inside the player that has hit it, making all knockback weapons a lot less useful.

    weapon:
        # Gives the weapon the sharpness enchantment
        # Set to 0 to disable
        sharpness: 10
        #[...]
    armor:
        # Gives the level of the protection enchantment (from 1 to 4)
        # Set to 0 to disable
        protection_all: 6
        #[...]

The automatically generated mob is always a Wither Skeleton, wearing a full set of Diamond armor and using a diamond axe. These 2 sections define what enchantment these items should have.