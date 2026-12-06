# Demon Client

This is a custom Minecraft client I made with the help of Claude, for general use and to boost Minecraft FPS, so the game runs smoothly even on a potato PC.

![Demon Client launcher](docs/home.png)

## How the launcher works

1. **First start:** you get a short setup. Pick your account, make your first instance, the launcher checks your PC (RAM, CPU, GPU) and picks a performance mode for it.
2. **Account:** sign in with your Microsoft account (the one that owns Minecraft) or just play offline with a username.
3. **Instances:** each instance is its own Minecraft setup (version + Fabric + mods + worlds). You can have as many as you want.
4. **Install:** when you hit Launch the first time, it downloads Minecraft, the right Java and Fabric by itself. You don't have to install anything yourself.
5. **FPS boost:** it adds a tuned pack of performance mods and sets RAM, Java flags and video settings based on your PC. Pick Quality, Balanced or Max FPS.
6. **Launch:** press Launch and you're in. The launcher can hide or close itself while you play.

![First start setup](docs/welcome.png)

## In-game stuff (Demon Client mod)

- **Right Shift:** opens the Demon Client menu: zoom, night vision, particles, chat tweaks, screen overlays and more
- **Right Control:** opens the overlay editor. 28 HUD overlays (FPS, CPS, keystrokes, armour, coords, potion effects...) that you can drag anywhere and restyle

## Microsoft sign-in and privacy

- You sign in on Microsoft's own page (microsoft.com/link). The launcher never sees your password.
- The launcher only uses Xbox Live and the Minecraft services API to get your Minecraft name, UUID and the game token needed to launch the Minecraft you own.
- Your sign-in stays on your PC. Nothing is sent to any Demon Client server.

## Status

Still in development. Not affiliated with Mojang or Microsoft. "Minecraft" is a trademark of Mojang Synergies AB.
