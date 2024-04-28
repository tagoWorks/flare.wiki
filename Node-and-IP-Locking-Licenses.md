# How to Lock Licenses with Flare and ValidationV2

> Your HWID (Hardware ID) is a unique identifier generated from specific hardware components of your computer system, such as the motherboard, hard drive, CPU, etc. Node locking is a licensing mechanism where software ties its license to a specific HWID or set of hardware identifiers. This ensures that the software can only be used on authorized systems with matching hardware identifiers, meaning it will only be **locked to one computer**.

## Using Flare Helper to Validate with HWID
1. Install the [Flare Helper](https://github.com/t-a-g-o/flare-helper) python package
   ```shell
   pip install flare-helper
   ```
2. Import the APIv2 and helper
   ```py
   from flare-helper import APIv2, Helper
   ```
3. Initialize the API and helper
   ```py
   helper = Helper()
   api = APIv2(
       apilink="server api link",  
       private_key="private key from identifiers.txt", 
       public_key="public key from identifiers.txt"
   )
   api.setprivate()
   api.setpublic()
   ```
4. By default, you can choose between HWID and IP locks. To specify in your code use helper.get_hwid() or helper.get_ip()
5. Validate a user
   ```py
   id = helper.get_hwid()
   api.auth(
       uniqueidentifier= id,
       activation_key=" ",
       login=" ", 
       password=" "
   )
   response = api.validate()
   if response.text == 'VALID':
       print("Hello, World!")

These will still return `VALID` or `INVALID` for you to use in your code, but it also adds `USED_ON_OTHER_DEVICE` or `USED_AT_DIFF_IP` to indicate when a key has been activated on a different machine ID or IP.

## Adding HWID Locking to Client Side Code _with requests_

### Create a gethwid() or getip() like below
#### Get system MAC and convert it to UUID
   ```py
   import subprocess, uuid
   def gethwid():
       mac = subprocess.check_output(['ipconfig', '/all']).decode().split('\n')
       mac = [line for line in mac if 'Physical Address' in line][0].split(':')[-1].strip()
       hwid = uuid.uuid5(uuid.NAMESPACE_DNS, mac)
       hwid = str(hwid)
       return hwid
   ```
#### Get system IP from Ipify
   ```py
   import requests
   def getip():
       response = requests.get('https://api.ipify.org?format=json')
       if response.status_code == 200:
          ip_address = response.json()['ip']
          return ip_address
   ```

### Change your validate request post to use V2
   ```py
   response = requests.post('https://api.yourdomain.com/validate-v2', data={'username': login, 'password': password, 'uniqueidentifier': gethwid()})
   ```
