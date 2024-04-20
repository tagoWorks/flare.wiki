# How to implement AKoDAuth into your code to use with Flare

> AKoDAuth provides simple functions. You can use the validate function, passing in your email and key variables. AKoDAuth handles all the decryption and checking behind the scenes, allowing you to focus on your main code. For example, you can use akodauth.isValid(username, password) to quickly login as long as you have the activation key file set somewhere else, without worrying about additional validation process.

## Implement AKoDAuth into your code
For now AKoDAuth can only be used for Python scripts. If you want to contribute and attempt to expand please feel free.
This code is for your program that you will be distributing.

1. Create a new folder and name it "auth"

2. Open the folder in terminal and download AKoDAuth
   ```sh
   curl https://raw.githubusercontent.com/t-a-g-o/akodauth/main/AKoDAuth/__init__.py -o __init__.py
   ```
3. Import the functions to your main code
   ```py
   import auth
   ```
4. Define your private & public key (`assets/identifiers.txt`)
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
