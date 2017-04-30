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