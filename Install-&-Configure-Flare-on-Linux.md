# How to Completely Setup Flare on Linux
> This guide will go through the necessities for Flare to work like a Discord bot, identifiers, and a watcher that needs to be running all the time. The watcher keeps your webserver updated with encrypted data for AKoDAuth to read.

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
### Make sure to change the APP settings in your discord server to restrict these commands!
As the owner, you can remove users cooldowns, add keys, and remove accounts that are registered to a key
* /removecooldown USERID
* /remove ACCOUNT-NAME
* /keyadd KEY LOCK-TYPE

## Prepare Flare on Linux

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
   pip3 install -r requirements.txt
   ```

4. Download the required node modules:
   ```sh
   npm install
   ```

### Install the [web dashboard](https://github.com/t-a-g-o/flare-dashboard) to input these values way easier, and to get your private/public identifiers

5. Open the `config.json` file with sudo nano, and input all the values
   * token: Your discord bot token
   * ownerID: The owner's user ID (will be allowed to add custom keys, remove cooldowns, and delete validated accounts)
   * guildID: The server ID which the bot will be in (for permission sets)
   * onlySendIn: The channel ID's where the bot will be allowed to respond
   * logChannel: The channel ID where the bot will send key activation logs
   * webdavDir: Local WebDAV path, by default it should be `/var/www/accs/`
   * webdavLink: Your public WebDAV Cloudflared tunneled link, it should be like `https://auth.yourdomain.com/`

6. CD into the `assets` directory and in run the python file in sudo in order to generate your `identifiers.txt` file and clone the repo
   * These keys are backed up as they should not ever be regenerated, if you publish your projects and use this key and later on change it you will not be able to validate any keys.
   ```shell
   sudo python3 watcher.py
   ```
7. View and save your keys somewhere:
   ```sh
   sudo nano identifiers.txt
   ```
8. Input your custom keys in the `validkeys.txt` file
   * Remember to make a new line for each new activation key
   * If your using ValidateV2 and are adding HWID or IP locks, add a colon followed by the lock type
     ```txt
     ABCD-1234-ABCD-1234:HWID
     ABCD-1234-ABCD-1234:IP
     ```

9. Modify the `blacklist.txt` file to add any additional blocked usernames, like your username or other developers.

10. Now create your [Flask API for Flare](https://github.com/tagoWorks/flare/wiki/Creating-an-API-Checkpoint)!