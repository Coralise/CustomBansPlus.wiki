# DiscordSRV Setup Guide
## Simple Messages
Channel Name: CustomBansPlus  
Insert `"CustomBansPlus": "<Disc Channel ID>"` into the `Channels:` key in DiscordSRV's config.yml.  
  
![](https://i.imgur.com/tElqw1r.jpeg)  
  
**Output:**  
  
![](https://i.imgur.com/Gv9VpWj.jpeg)

## Alert Messages
An example of an alert would be:  
  
![](https://i.imgur.com/geyB7PS.jpeg)  
  
To achieve this, open up DiscordSRV's alerts.yml and insert the following under the `Alerts:` key and on the same margin (without indents):  
```yaml
- Trigger: BanEvent
  Conditions:
  - "silent == false"
  Channel: Ban
  Embed:
    Color: "#ff2525"
    Author:
      ImageUrl: "https://crafatar.com/avatars/${#event.getPlayerUuid()}?overlay"
      Name: "${#event.getPlayerName()} was banned by ${#event.getStaffName()}\nReason: ${#event.getReason()}\nDuration: ${#event.getDuration()}"
- Trigger: IPBanEvent
  Conditions:
  - "silent == false"
  Channel: IPBan
  Embed:
    Color: "#ff2525"
    Author:
      ImageUrl: "https://crafatar.com/avatars/${#event.getPlayerUuid()}?overlay"
      Name: "${#event.getPlayerName()} was IP banned by ${#event.getStaffName()}\nReason: ${#event.getReason()}\nDuration: ${#event.getDuration()}"
- Trigger: MuteEvent
  Conditions:
  - "silent == false"
  Channel: Mute
  Embed:
    Color: "#b049ec"
    Author:
      ImageUrl: "https://crafatar.com/avatars/${#event.getPlayerUuid()}?overlay"
      Name: "${#event.getPlayerName()} was muted by ${#event.getStaffName()}\nReason: ${#event.getReason()}\nDuration: ${#event.getDuration()}"
- Trigger: UnbanEvent
  Conditions:
  - "silent == false"
  Channel: Unban
  Embed:
    Color: "#f3f3f3"
    Author:
      ImageUrl: "https://crafatar.com/avatars/${#event.getPlayerUuid()}?overlay"
      Name: "${#event.getPlayerName()} was unbanned by ${#event.getStaffName()}."
- Trigger: UnmuteEvent
  Conditions:
  - "silent == false"
  Channel: Unmute
  Embed:
    Color: "#f3f3f3"
    Author:
      ImageUrl: "https://crafatar.com/avatars/${#event.getPlayerUuid()}?overlay"
      Name: "${#event.getPlayerName()} was unmuted by ${#event.getStaffName()}."
- Trigger: KickEvent
  Conditions:
  - "silent == false"
  Channel: Kick
  Embed:
    Color: "#52ca52"
    Author:
      ImageUrl: "https://crafatar.com/avatars/${#event.getPlayerUuid()}?overlay"
      Name: "${#event.getPlayerName()} was kicked by ${#event.getStaffName()}\nReason: ${#event.getReason()}"
- Trigger: WarnEvent
  Conditions:
  - "silent == false"
  Channel: Warn
  Embed:
    Color: "#ff0003"
    Author:
      ImageUrl: "https://crafatar.com/avatars/${#event.getPlayerUuid()}?overlay"
      Name: "${#event.getStaffName()} warned ${#event.getPlayerName()}\nReason: ${#event.getReason()}"
```
  
Afterwards, add `Ban, IPBan, Mute, Kick, Warn, Unban, and Unmute` channels to DiscordSRV's config.yml `Channels:` key just like in the Simple Messages section.  
  
![](https://i.imgur.com/0X72NVu.jpeg)  
  
You may choose to edit the `Color:`, `ImageUrl:`, and `Name:` freely. Editing anything else is discouraged, unless you know what you're doing.  
  
The following are the available placeholders:
```
\n - New line
${#event.getPlayerName()} - Player Name
${#event.getPlayerUuid()} - Player UUID
${#event.getStaffName()} - Staff Name
${#event.getReason()} - Punishment Reason
${#event.getDuration()} - Punishment Duration
```
Please note that not all placeholders are available to every punishment, such as the KickEvent and GetDuration, since there is no duration in the kicking of a player.