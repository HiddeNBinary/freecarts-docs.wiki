# Installation Guide

## Prerequisites
1. **Minecraft Server** running version 1.17 or higher
2. **Java 17** or higher installed
3. **PacketEvents** plugin (for WASD controls)
4. **Vault** plugin (for economy features)
5. An **Economy plugin** of your choice (optional)
6. A **Permission plugin** of your choice (optional)

## Installation Steps

### 1. Download FreeCarts
Download the latest version from [Releases](https://github.com/yourusername/freecarts/releases)

### 2. Install Dependencies
FreeCarts requires PacketEvents and vault as a dependency.

For economy features (optional):
- Download [Vault](https://www.spigotmc.org/resources/vault.34315/)
- Download an economy plugin for example: [EssentialsX](https://www.spigotmc.org/resources/essentialsx.9089/)


### 3. Install the Plugin
1. Stop your server
2. Place `Freecarts-Spigot-X.X.jar` in your `plugins/` folder
3. Place PacketEvents, Vault and economy plugin in `plugins/` folder
4. Start your server

### 4. First-Time Setup
The plugin will automatically create:
```
plugins/FreeCarts/
├── config.yml
├── lang/
│   ├── en_us.yml
├── models/
│   ├── carts/
│   └── fuelstation/
└── garage/
    ├── garage-slots.yml
    └── garage-upgrades.yml
```

### 5. Configure (Optional)
Edit `config.yml` to customize:
- Fuel consumption rates
- Speed settings
- Upgrade costs
- Garage settings
- Database connection (for server-networks)

### 6. Reload
Run `/freecart reload` to apply changes (some features may require restarting the server)

## Updating
1. Stop your server
2. Replace the old jar with the new one
3. Start your server
4. Existing data is preserved automatically
5. Some updates may require you to delete the old config.yml in order to let the plugin generate the updated file

## Troubleshooting
- **Fuel stations not working?** Check you're on Minecraft 1.19.4+
- **Commands not working?** Verify permissions are set correctly
- **Database errors?** Check MySQL credentials in config.yml