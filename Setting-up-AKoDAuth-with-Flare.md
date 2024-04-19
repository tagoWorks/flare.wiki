# How to implement AKoDAuth into your code to use with Flare

> AKoDAuth provides simple functions. You can use the validate function, passing in your email and key variables. AKoDAuth handles all the decryption and checking behind the scenes, allowing you to focus on your main code. For example, you can use akodauth.isValid(username, password) to quickly login as long as you have the activation key file set somewhere else, without worrying about additional validation process.

## Create a Discord Bot
1. Go to the Discord Developer Portal at https://discord.com/developers/applications and click on "New Application." Enter a name for your application and click "Create."

2. In your application's settings, navigate to the "Bot" tab and click on "Add Bot." Confirm the creation of the bot.

3. Under bot settings, click on the "Bot" section, and under Token click on "Copy" to copy your bot's token. This token is like a password and should be kept private.

4. Under the "OAuth2" tab, select the "bot" scope and Administrator permissions. Copy the generated invite link and paste it into your web browser. 

5. Select a server to invite your bot to.

6. On the Discord authorization screen, authorize your bot to join the selected server by clicking "Authorize."

### Member usage
Users in your Discord server can validate their keys by running the command "/validate ACTIVATION-KEY LOGIN PASSWORD".
Any member of you discord server by default will be set to a 30 day cooldown in order to prevent any type of fraud. To change this cooldown you can edit the "'const remainingTime = Math.ceil((30 * 24 * 60 * 60 * 1000 - (Date.now() - lastUsage)) / (1000 * 60 * 60 * 24));" line in `commands/validate.js` to a set amount of milliseconds.

### Owner usage
As the owner, you can remove users cooldowns, add keys, and REMOVE accounts that are registered to a key
* /removecooldown USERID
* /remove ACCOUNT-NAME
* /keyadd KEY

## Prepare Flare on Ubuntu/Linux

1. Clone the repo:
   ```sh
   git clone https://github.com/tagoworks/flare
   ```
   
2. CD into the folder:
   ```sh
   cd flare
   ```   

3. Download required python modules:
   ```sh
   pip install -r requirements.txt
   ```

4. Download the required node modules:
   ```sh
   npm install
   ```
   
5. Open the `config.json` file with sudo nano, and input all the values
   * token: Your discord bot token
   * ownerID: The owner's user ID (will be allowed to add custom keys, remove cooldowns, and delete validated accounts)
   * guildID: The server ID which the bot will be in (for permission sets)
   * onlySendIn: The channel ID's where the bot will be allowed to respond
   * logChannel: The channel ID where the bot will send key activation logs
   * webdavDir: Local WebDAV path, by default it should be `/var/www/accs/`
   * webdavLink: Your public WebDAV, Cloudflared tunneled link.

6. CD into the `assets` directory and in run the python file in sudo in order to generate your `identifiers.txt` file and clone the repo
   * These keys are backed up in your Document folder as they should not ever be regenerated, if you publish your projects and use this key and later on change it you will not be able to validate any keys.
   * Check your webserver link and make sure Flare is reading and writing properly! You should see text reading "Your Auth Server Is Up!"
   ```shell
   sudo python watcher.py
   ```
7. View and save your keys somewhere:
   ```sh
   sudo nano identifiers.txt
   ```
8. Input your custom keys in the `validkeys.txt` file
   * Remember to make a new line for each new activation key

9. Modify the `blacklist.txt` file to add any additional blocked usernames, like your username or other developers.

10. Check your webserver IP in a browser to make sure Flare is properly reading and writing to it

## Implement AKoDAuth into your code
For now AKoDAuth can only be used for Python scripts. If you want to contribute and attempt to expand please feel free.
This code is for your program that you will be distributing.

1. Download the [Activating Keys Auth Package](https://github.com/t-a-g-o/akodauth):
   ```sh
   pip install AKoDAuth
   ```
2. Import the package to your main code
   ```py
   import AKoDAuth as auth
   ```
3. Define your private & public key (`assets/identifiers.txt`)
   ```py
   auth.privatekey('hehSUUXf3m33ns9Hwenj')
   auth.publicserverkey('jweikAAAA-jemef-efj-_eneiebeufu_38h')
   ```
4. Set service to webdav, not doing so will prevent AKoDAuth from working
   ```py
   auth.service('webdav')
   ```
5. **OPTIONAL** If you've changed the WebDAV location from the default 'accs', you must specify that in order for AKoDAuth to work with NO slashes
   ```py
   auth.customWebDAVLocation('customlocationhere')
   ```
6. Have a way for the user to input their username and key
   *username and password can be anything*
   ```py
   auth.setActivationKey('ABCD-1234-ABCD-1234')
   username = input("Enter your username: ")
   password = input("Enter your password: ")
   ```
7. Check if the login exists and the key is valid
   ```py
   if auth.isValid(username, password) == False:
      print("Invalid username or key")
   else:
      # Run your main code here
   ```
8. Obfuscate your code (optional)
 In order to hide your private key and licensing website link, I recommend you obfuscate your code with a python obfuscator. [Hyperion](https://github.com/billythegoat356/Hyperion) is very advanced. Additionally, if you create an executable from your python code it will be difficult to decompile.
