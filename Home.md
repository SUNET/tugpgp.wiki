Welcome to the tugpgp wiki!


The `OpenPGP key` generated via this application will have a `RSA4096` primary key with signing and certification capability, and one subkey  for `encryption` and one for `authentication`. By default the keys will have 1 year of expiry.

The touch method is `Fixed` for `decryption` and `signature`, for `ssh authentication` it is of mode `On`. 


We tested it against Yubikey5 and Yubikey 4. It will also disable OTP application in your Yubikey.

## Installation

### Via direct standalone application

You can download the latest [0.1.3a1 version](https://kushaldas.in/tugpgp.bin) for Linux. It should work from Ubuntu 22.04 and above versions. We also have the [0.1.3a2 DMG](https://kushaldas.in/Tugpgp-0.1.3a2.dmg) for Apple Silicon Macs.

Verify the `sha256sum` of the files before executing.

```
371a1b3914d567d0d2e20b52912064d6a100c32fc4f22835339d5e31e46dde15  tugpgp.bin
7bb5317022a9be9a0096a29b0ce8212657943ee337bf761a74d3838acc8cdcd1  Tugpgp-0.1.3a2.dmg

```

### Via uv using package from PyPi

[uv](https://docs.astral.sh/uv/getting-started/installation/) is a modern tool for Python projects. We can use the same to install and run `tugpgp` on both Mac and Linux.

First install `uv` itself.

```
$ curl -LsSf https://astral.sh/uv/install.sh | sh
```

Make sure it is at least `0.5.18` version.

```
$ uv --version
uv 0.5.18
```

Then run the application (you need Internet connection for this).

```
$ uvx tugpgp
```


## User Guide

Start the application and keep one (or more) Yubikey ready. We will erase and upload new OpenPGP keys to this Yubikey.

![start](https://github.com/user-attachments/assets/1e282deb-2635-46a7-8eab-7b96a2078e82)


Click next.


![user_input](https://github.com/user-attachments/assets/9bbf339f-f8c1-420e-9a3c-625f39a6fe21)

Fill up your name and all the email IDs you want in the key, one email address per line.
Choose a temporary password (4+ words please).

After you click next, the application will generate the key and show you the next screen.

![wait_for_yubikey](https://github.com/user-attachments/assets/e16b7e29-f7d7-4d90-88cb-5f7ecff5e72e)


If you click next, and no Yubikey is attached to the computer, it will show you the error message in red. Connect only the new Yubikey and then click next and then finally click on the "Upload" button.

![Tugpgp_004](https://user-images.githubusercontent.com/272303/205911952-a2a82060-475d-4e00-95b1-c6b4dd28bb8f.png)


![yubikey_confirmation](https://github.com/user-attachments/assets/baafb37f-6bf9-4fb3-a474-90671b14a8f7)

If you click next, it will upload the OpenPGP key to the Yubikey.

![uploading](https://github.com/user-attachments/assets/11e7f264-f795-422f-9a0d-9bde3da36427)

The following screen will let you know that the upload was successful. 

![upload_success](https://github.com/user-attachments/assets/b9d78619-4254-4877-adb6-138910de6ab2)



Next, select a directory to save the `Public` key. This file is important as you will have to use it in all the places. It will also have a `ssh` public key with the name starting with `ssh-`.

![saving_key](https://github.com/user-attachments/assets/339f7552-1362-47a7-862e-97069279e269)


Then set the user pin (6+ characters) for daily use of the Yubikey, and then one admin pin (8+ characters).

![user_pin](https://github.com/user-attachments/assets/0e8b68b9-6108-4254-bc60-0d00b740e459)

![admin_pin](https://github.com/user-attachments/assets/cb2ff3c8-8b40-4e9d-80e6-008e3fceae06)



And then you will reach the final screen, click on "Create backup" and repeat the steps of uploading the OpenPGP key to another Yubikey.


![last_window_backup](https://github.com/user-attachments/assets/4d7f5aa3-4807-4888-b260-54ef97c67c0f)

Next, you should import the newly generated key via the command into the tool of your choice.

```
$ gpg --import ~/5D18C5B6A8A012397201E419ACED1B53D69D4089.pub
```

