### The final sequence doesn't start, even if I killed all the mobs!

Please be mindful of some Minecraft/Spigot-related issues, precisely:

- Creeper's explosions don't call an EntityDeath event
- Silverfish might hide themselves inside stone/stonebrick and make monster eggs

Due to these issues, the kills might not get counted correctly. Disable these two mobs and you should be good to go.