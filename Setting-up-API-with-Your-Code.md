# How to Implement AKoDAuth API* Into Your Code

> The AKoDAuth Flask API is a tool for secure user authentication and access control. With customizable database settings, it gives flexibility in deployment across various platforms. Through encryption and decryption functionalities, it securely manages activation keys, private keys, and public keys. The API includes node locking capabilities, restricting access to authorized devices. By cross-referencing hardware IDs, it ensures that user accounts are not used on different devices.
### Use [ValidateV2](https://github.com/tagoWorks/flare/wiki/Node-and-IP-Locking-Licenses) to add HWID/Node locking or IP locking to your license keys

## Implement Flare Helper
1. Install the [Flare Helper](https://github.com/t-a-g-o/flare-helper) python package
   ```shell
   pip install flare-helper
   ```
2. Import the API from the helper
   ```py
   from flare import API
   ```
3. Initialize the API
   ```py
   api = API(
       apilink="server api link",  
       private_key="private key from identifiers.txt", 
       public_key="public key from identifiers.txt"
   )
   api.setprivate()
   api.setpublic()
   ```
4. Validate a user
   ```py
   api.auth(
       activation_key=" ",
       login=" ", 
       password=" "
   )
   response = api.validate()
   if response.text == 'VALID':
       print("Hello, World!")

**OPTIONAL** In order to hide your private key and licensing website link, I recommend you obfuscate your code with a python obfuscator. [Hyperion](https://github.com/billythegoat356/Hyperion) is very advanced. Additionally, if you create an executable from your python code it will be difficult to decompile.

#### *NOTE: The AKoDAuth API provided is heavily modified to work with Linux and Flare