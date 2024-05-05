# Information about the API text return codes
> The API uses a bunch of different text return codes to indicate successes, and errors. This page will have all the return text codes (like VALID, or INVALID) and their meanings. Along with a return text code, all API requests return a HTTP error code as well (like 200, or 401) but the text codes give more detail about the action.

# Key POST Requests
#### The key posts requests are the requests sent containing your API link, private key, and public key

* INVALID_NOMATCH - The public identifier is invalid and the public key cannot be decrypted
* NO_LINK_INPUT - The API link field in the config file is empty or the file is corrupted/not found
* INVALID - There was an internal server error while setting the key
* PUB_ERROR - There was an error getting the key from the POST request
* PUB_SET - The public key was set successfully
* PRIV_SET- The private key was set successfully
* PRIV_ERROR - There was an error setting the private key

## ValidateV1
#### ValidateV1 is the original Validating function from AKoDAuth, with minimal changes suited for Linux

* INVALID_FIELDS - One or more fields are incomplete or unretrievable
* VALID - The credentials match ones found on the database
* INVALID - There was an error matching any credentials to the database, and therefor the account is invalid

## ValidateV2
#### ValidateV2 is the additional validation API tool that is used to validate hard-locked keys. It includes a few more return codes for this addition

* INVALID_FIELDS - One or more fields are incomplete or unretrievable
* NO_IDENTIFIER_USE_V1 - There was no hard-lock identifier attached to the license key, and you most likely need to use ValidateV1
* VALID - The credentials and unique identifier match ones found on the database
* VALID_LOCKED - The credentials match ones found on the database, and the key was locked to the running machine
* USED_ON_OTHER_DEVICE - The credentials match ones found on the database, however the unique identifier does not match
* INVALID - There was an error matching any credentials to the database, and therefor the account is invalid