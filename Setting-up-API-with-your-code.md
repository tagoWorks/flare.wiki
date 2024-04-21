# How to implement AKoDAuth API into your code

> AKoDAuth provides simple functions. You can use the validate function, passing in your email and key variables. AKoDAuth handles all the decryption and checking behind the scenes, allowing you to focus on your main code. 

## Implement AKoDAuth into your code
For now AKoDAuth can only be used for Python scripts. If you want to contribute and attempt to expand please feel free.
This code is for your program that you will be distributing.

1. Set and post your private and public key
   ```py
   private_key = "private key from identifiers.txt"
   publicserverkey = "public key from identifiers.txt"
   requests.post('http://api.yourdomain.com/privatekey', data={'privatekey': private_key})
   requests.post('http://api.yourdomain.com/publickey', data={'link': publicserverkey})
   ```
2. Create a way to input activation key, username, and login
   ```py
   activationkey = input ("Enter activation key: ")
   username = input("Enter username: ")
   password = input("Enter password: ")
3. Creata a post request to your API to check for the account credentials
   ```py
   requests.post('http://yourusername.pythonanywhere.com/setactivationkey', data={'key': activationkey})
   response = requests.post('http://api.yourdomain.com/validate', data={'username': username, 'password': password})
   ```
4. If the response is "VALID", start your code!
   ```py
   if response.text == "VALID":
     print("Hello, World!")
    ```
5. **OPTIONAL** In order to hide your private key and licensing website link, I recommend you obfuscate your code with a python obfuscator. [Hyperion](https://github.com/billythegoat356/Hyperion) is very advanced. Additionally, if you create an executable from your python code it will be difficult to decompile.