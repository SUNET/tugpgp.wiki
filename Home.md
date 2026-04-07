Welcome to the tugpgp wiki!


The `OpenPGP key` generated via this application will have a `RSA4096` primary key with signing and certification capability, and one subkey  for `encryption` and one for `authentication`. By default the keys will have 1 year of expiry.

The touch method is `Fixed` for `decryption` and `signature`, for `ssh authentication` it is of mode `On`. 


We tested it against Yubikey5. It will also disable OTP application in your Yubikey.

## Installation

We have the pre-built binaries for Apple Silicon Macs and Debian 13, sid, Ubuntu 25.10 and Fedora 43 in the [latest release](https://github.com/SUNET/tugpgp/releases/tag/v0.3.1)

The page also has the OpenPGP signatures for anyone to verify against [Kushal's OpenPGP key](https://keys.openpgp.org/vks/v1/by-fingerprint/A85FF376759C994A8A1168D8D8219C8C43F6C5E1).

## User Guide

Start the application and keep one (or more) Yubikey ready. We will erase and upload new OpenPGP keys to this Yubikey.


![start](https://github.com/user-attachments/assets/c6c34414-3000-4471-a91e-3f488d8d42f5)



Click next.

![user_input](https://github.com/user-attachments/assets/788b5641-389b-4f4f-8f16-860f6b3a5313)



Fill up your name and all the email IDs you want in the key, one email address per line.
Choose a temporary password (4+ words please).

After you click next, the application will generate the key and show you the next screen.

![wait_for_yubikey](https://github.com/user-attachments/assets/c5993b77-f7a2-49ca-a8e0-08bf423ac99a)


If you click next, and no Yubikey is attached to the computer, it will show you the error message in red. Connect only the new Yubikey and then click next and then finally click on the "Upload" button.

![yubikey_missing](https://github.com/user-attachments/assets/59422130-3608-4c36-8db5-4333053b33bf)

![yubikey_confirmation](https://github.com/user-attachments/assets/0b416fc6-3e90-4573-9568-7524ca06c2e1)


If you click next, it will upload the OpenPGP key to the Yubikey.

The following screen will let you know that the upload was successful. 

![upload_success](https://github.com/user-attachments/assets/5c2b3a3d-4e33-4330-a439-7a812a6ca01c)


Next, select a directory to save the `Public` key. This file is important as you will have to use it in all the places. It will also have a `ssh` public key with the name starting with `ssh-`.

![select_directory](https://github.com/user-attachments/assets/675f07e4-cdfd-4a24-94fb-3b60aa3cb93b)

![saving_keys](https://github.com/user-attachments/assets/7f867700-1bbe-4764-8ccd-387f7060eb99)


Then set the user pin (6+ characters) for daily use of the Yubikey, and then one admin pin (8+ characters).

![user_pin](https://github.com/user-attachments/assets/29870003-c83e-4cd8-90bc-f391483a34c4)

![admin_pin](https://github.com/user-attachments/assets/5afbbc96-d8f7-45d0-abef-506b35ecf0f0)


And then you will reach the final screen, click on "Create backup" and repeat the steps of uploading the OpenPGP key to another Yubikey.

![last_screen_backup](https://github.com/user-attachments/assets/1938894a-9848-4e1c-bc29-44452cb7037d)



Next, you should import the newly generated key via the command into the tool of your choice.

```
$ gpg --import ~/5D18C5B6A8A012397201E419ACED1B53D69D4089.pub
```

You will also your `ssh` public key in the home directory. Example:

```
ssh-5D18C5B6A8A012397201E419ACED1B53D69D4089.pub
```