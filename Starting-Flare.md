# **How to start Flare (all services required)**
> Flare depends on all 5 services in order to validate, add, and update user data. These services include the Cloudflare Docker container, the Discord bot, the key watcher/encryptor, the Apache webserver and the Flask API. This page will show you how to start all these services assuming you saved the Cloudflare command.

## For Ubuntu or Desktop Linux based

### Apache Webserver
1. Open a new terminal 
2. Run your Cloudflare shell command
   ```shell
   sudo systemctl start apache2.service
   ```

### Cloudflare Docker Container
1. In the same terminal
2. Run your Cloudflare shell command
   ```shell
   sudo sh Cloudflare.sh
   ```

### Discord Bot
1. Open a new, seperate terminal 
2. CD into the Flare directory
3. Run the main.js file using node
   ```shell
   node .
   ```

### Key/Account Watcher
1. Open a new, seperate terminal 
2. CD into the Flare/assets directory
3. Run the watcher python script using
   ```shell
   sudo python3 watcher.py
   ```

### Flask API
1. Open a new, seperate terminal 
2. CD into the Flare/api directory
3. Start the environment
   ```shell
   source env/bin/activate
   ```
4. Run the API python script
   ```shell
   sudo python3 apiauth.py
   ```

#### View Your Webservers
1. Open a web browser and enter your Cloudflare link for WebDAV (port 80). (For example, https://auth.yourdomain.com/).
   * You should see "Your Auth Server Is Up!"
1. Open a web browser and enter your Cloudflare link for the API (port 5000). (For example, https://api.yourdomain.com/).
   * You should see "Not Found"