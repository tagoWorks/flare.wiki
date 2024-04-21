# How to create and set Hardware/Node Locking Licenses

> Your HWID (Hardware ID) is a unique identifier generated from specific hardware components of your computer system, such as the motherboard, hard drive, CPU, etc. Node locking is a licensing mechanism where software ties its license to a specific HWID or set of hardware identifiers. This ensures that the software can only be used on authorized systems with matching hardware identifiers, meaning it will only be **locked to one computer**.

## Adding HWID Locking to Client Side Code

### Create a gethwid method like below
   ```py
   def gethwid():
       mac = subprocess.check_output(['ipconfig', '/all']).decode().split('\n')
       mac = [line for line in mac if 'Physical Address' in line][0].split(':')[-1].strip()
       hwid = uuid.uuid5(uuid.NAMESPACE_DNS, mac)
       hwid = str(hwid)
       return hwid
   ```

### Change your validate request post to use V2
   ```py
   response = requests.post('https://api.yourdomain.com/validate-v2', data={'username': login, 'password': password, 'type': 'HWID', 'uniqueidentifier': gethwid()})
   ```

This will still return `VALID` or `INVALID` for you to use in your code, but it also adds `USED_ON_OTHER_DEVICE` to indicate when a key has been activated on a different machine ID.