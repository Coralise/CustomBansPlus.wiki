### Local Version
The local version of the plugin uses a yaml format for all functions. This means that players, bans, mutes, histories, and reports, all have their own yaml files which the plugin saves and retrieves data from.

### SQL Version
The SQL version of the plugin uses a MySQL Database. It will create it's own schematic in your connection named "cbp" and creates the following tables:
- players
- player_histories
- active_bans
- active_mutes  

More tables may be added in future updates, such as a reports table for the report feature.

Note that directly editing the yaml files (aside from the config.yml file) in the local version or the tables in the SQL version is not game-breaking, but is discouraged, since it follows a strict protocol within the plugin and requires you to completely restart your server in order for these changes to take effect. It's best to just use the plugin's in-game commands if you wish to change anything within the data.

***

### **Installation:**
1. Download the jar file from the links below.
2. Place the jar file in your plugins folder.
5. You're all set!

**v3.2.11 and below:**  
At the first launch, the plugin will only create a config.yml and disables itself. In there, you can toggle and input your SQL Database (optional), as well as configure any in-game messages you want.
Restart the server to continue its installation. Remember to save config.yml if you did any changes.


### **Softdependencies:**
The plugin needs Vault plugin for the balance deduction (entirely optional).

***

To view the config.yml, click [here](https://github.com/Coralise/CustomBansPlus/wiki/config.yml).