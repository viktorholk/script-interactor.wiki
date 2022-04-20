## Initial setup
Run the application first to create the necessary config files.  
Open the `settings.json` in your config folder.  
It will look something like this:
````
{
    "client": {
        "username": "",     // USERNAME OF YOUR BOT
        "oauth": "",        // OAuth TOKEN FOR YOUR BOT
        "channel": ""       // THE CHANNEL THE BOT WILL LISTEN IN
    },
    "prefix": "!",          // THE PREFIX OF THE BOT COMMANDS
    "cooldown": 5,          // THE GLOBAL COOLDOWN FOR ALL SCRIPTS
    ...
````
Fill in your bot's credentials.
* Getting an OAuth token  
  Go to [twitchapps.com/tmi/](https://twitchapps.com/tmi/) to generate your token.  
  **DO NOT SHARE THIS TOKEN WITH ANYONE**

Remember that each time you change the configuration or add new scripts, restart the application.
### Administrative Privileges
The appliation requires to be run as administrator.  
This is because a lot of the scripts will not be working as intended otherwise.
* Enable administrator privileges for the exectuable  
Right click on the executable, go to the compatibility page and enable `Run this program as an administrator` under the settings.  
![run-as-administrator.png](https://github.com/ttv-interactive/docs/blob/main/script-interactor/images/run-as-administrator-exe.png?raw=true)
* Enable administrator privileges for the terminal  
If you're running the applicaton through the terminal. The terminal has to also be run with elevated privileges.  
When opening the terminal make sure you right click and `Run as administrator`  
