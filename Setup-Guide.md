![Setup Guide](https://i.imgur.com/HIqSLMV.png)
***
This page will show you how to easily set up the permissions of your staff team for each feature.
# Ban/Mute Function
Let `(x)` be either ban or mute.

`custombansplus.(x)` gives the user access to /ban or /mute.  
  
Afterwards, you will need to give them which ban values they can use. These are:  
`custombansplus.(x).values.duration` to give them access to duration values (e.g. 12h, 3d).  
`custombansplus.(x).values.permanent` to give them access to the permanent value.; and    
`custombansplus.(x).values.all` to give them access to all of the above.  
  
Exclusively, for bans, `custombansplus.ban.values.severities` to will give them access to the severities.
  
**Note:** The staff member will be able to access and use every severity if they have the permission, regardless of their duration.  
  
Next, you will then set up the limits of their duration. you can do this by doing:  
`custombansplus.(x).limit.`, followed by the desired duration you want to limit.  
Example: `custombansplus.ban.limit.30d` will cap the staff member's max duration at 30d. If they entered a value higher than that, it will automatically change to their max cap, or in this case, 30d.  
If you don't want to put any limit, you can just give them `custombansplus.(x).limit.unlimited`.  
  
**Note:** If you skip this step, the plugin will default to a limit of 1d only.