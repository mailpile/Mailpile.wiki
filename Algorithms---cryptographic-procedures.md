This page is based on reading code from commit 8013563 dated 2018-05-04 and tests performed with it. It is known to be incomplete and there may errors or omissions!

## Crypto icons and controls

#### Compose window - recipient (To, CC, BCC):    
**No icon:** No key or gpg key trust unknown   
Hover and click `Find Encryption Keys` to pop up a box with **_available keys_**.   
**Padlock, closed, green:** key available.   
Hover and click `Show Encryption Keys`to pop up a box with **_available keys_**.   
  
**_Available keys_** are displayed with name, email address, fingerprint and one to five stars indicating trust level (five stars - green, four stars - blue, two stars - yellow).      
Keys on the keychain are marked `This key is on your key chain`.   
Keys not on the keychain, received as email attachments, are presented with an `Import Key` button.   
A displayed key can be selected by clicking on it.

#### Compose window - Crypto state (lower right)
**Plaintext/ciphertext:**   
**Padlock, closed, green:** Ciphertext will be sent.   
**Padlock, open, yellow:** Missing keys for at least one recipient. Plaintext will be sent.   
**Padlock, open, grey:** Plaintext will be sent.   
User can toggle by clicking on icon if needed keys are available.

**Unsigned/signed:**
**Hashmarks, grey:** Message will not be signed.   
**Checkmark, green:** Message will be signed.   
User can toggle by clicking on icon if sender key is available.

#### Received message window - Crypto state (top, under Subject line)
**Plaintext/ciphertext:**
**No icon:** Message was received as plaintext.
**Padlock, closed, green + ENCRYPTED:** Message was received as ciphertext.   

**Unsigned/signed:**
**No icon:** Message will not be signed.   
**Checkmark, blue + UNVERIFIED:** Message was signed, signature was good, key not trusted.
**Checkmark, green + VERIFIED:** Message was signed, signature was good, key is trusted.
