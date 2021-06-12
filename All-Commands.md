![Commands](https://i.imgur.com/xDU1a8V.png)
### Custom Bans Plus' Full List of Commands

**<> - Required**  
**[] - Optional**

| Command                                                      | Alias       | Function                                                                                         |
|--------------------------------------------------------------|-------------|--------------------------------------------------------------------------------------------------|
| /ban [-s] \<player\> \<severity#/duration/permanent\> \<reason\>   |             | Bans specified player. [-s] does not announce to the server.                                     |
| /ipban [-s] \<player\> \<severity#/duration/permanent\> \<reason\> |             | IP Bans specified player. [-s] does not announce to the server.                                  |
| /kick [-s] \<player\> \<reason\>                                 |             | Kicks specified player. [-s] does not announce to the server.                                    |
| /warn [-s] \<player\> \<reason\>                                 |             | Warns specified player. [-s] does not announce to the server.                                    |
| /mute [-s] \<player\> \<duration\> \<reason\>                      |             | Mutes specified player. [-s] does not announce to the server.                                    |
| /unmute [-s] \<player\>                                        |             | Unmutes a player. [-s] does not announce to the server.                                          |
| /unban [-s] \<player\>                                         |             | Unbans specified player. [-s] does not announce to the server.                                   |
| /alts \<player\>                                             |             | Shows the player's list of alternate accounts.                                                   |
| /history \<player\>                                            | /hist       | Shows specified player's punishment history.                                                     |
| /custombans help                                             | /cb, /cbp   | Shows a help page.                                                                               |
| /custombans menu                                             | /cb, /cbp   | Opens up the GUI Main Menu.                                                                      |
| /custombans purge altaccounts                                | /cb, /cbp   | Resets alternate account logs. Use to clean memory.                                              |
| /custombans purge histories                                  | /cb, /cbp   | Resets player histories.                                                                         |
| /custombans banpage \<temp/perm\> set                          | /cb, /cbp   | Sets the temp/perm ban page to your liking.                                                      |
| /custombans banpage \<temp/perm\> test                         | /cb, /cbp   | Mock bans the sender's connection. Use to test out ban pages.                                    |
| /custombans kickpage set                                     | /cb, /cbp   | Sets the kick page to your liking.                                                               |
| /custombans kickpage test                                    | /cb, /cbp   | Mock kicks the sender's connection. Use to test out kick page.                                   |
| /custombans defaultreason set                                | /cb, /cbp   | Sets a new default reason.                                                                       |
| /custombans announcer \<ban/ipban/mute/warn/kick\> set         | /cb, /cbp   | Sets a new announcer.                                                                            |
| /custombans announcer \<ban/ipban/mute/warn/kick\> test        | /cb, /cbp   | Tests the announcer on the sender.                                                               |
| /severities help                                             | /sev, /sevs | opens up a help page.                                                                            |
| /severities                                                  | /sev, /sevs | List all severities.                                                                             |
| /severities add                                              | /sev, /sevs | Adds a new severity with default options.                                                        |
| /severities delete \<number\>                                  | /sev, /sevs | Deletes an existing severity.                                                                    |
| /severities edit \<number\> \<option\> \<value\>                   | /sev, /sevs | Edits an existing severity's value.                                                              |
| /report \<player\> \<report\>                                    |             | Reports the player and notifies the staff team.                                                  |
| /reports show \<player\>                                       |             | Opens a GUI containing all reports made towards the player.                                      |
| /reports list                                                |             | Opens a GUI listing all reports that are made.                                                   |
| /reports blacklist \<add/remove\> \<player\>                     |             | Adds or removes player from the reports blacklist, disabling them from using the report command. |
| /banlist | | Shows all banned players grouped by ban type. |
| /staffhistory \<player\> | /staffhist | Shows all punishments given by the player. |