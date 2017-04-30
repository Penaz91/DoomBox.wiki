### The starting sequence works, particles are displayed, but mobs don't appear!

Check for your world's difficulty level, if you're in peaceful mode or you have any anti-mob spawn regions enabled mobs will try to be spawned and will be erased immediately.

### The final sequence doesn't start, even if I killed all the mobs!

Please be mindful of some Minecraft/Spigot-related issues, precisely:

- Creeper's explosions don't call an EntityDeath event
- Silverfish might hide themselves inside stone/stonebrick and make monster eggs

Due to these issues, the kills might not get counted correctly. Disable these two mobs and you should be good to go.