Welcome to the tugpgp wiki!


The `OpenPGP key` generated via this application will have a `RSA4096` primary key with signing and certification capability, and one subkey  for `encryption` and one for `authentication`. By default the keys will have 1 year of expiry.

We tested it against Yubikey5 and Yubikey 4. It will also disable OTP application in your Yubikey.

You can download the latest [1.3.1beta version](https://kushaldas.in/tugpgp.bin) for Linux. It should work from Ubuntu 22.04 and above versions.

```
9104baaff577f97b153ea34417a10fad65938074  tugpgp.bin
```


## User Guide

Start the application and keep a Yubikey ready. We will erase and upload new OpenPGP keys to this Yubikey.

![Tugpgp_001](https://user-images.githubusercontent.com/272303/205911527-45886f0c-de3d-4809-b741-94aecf5631d1.png)

Click next.

![Tugpgp_002](https://user-images.githubusercontent.com/272303/205911572-3a795e56-55b3-4ae9-9f91-fd46e36ecd4a.png)

Fill up your name and all the email IDs you want in the key, one email address per line.
Choose a temporary password (4+ words please).

After you click next, the application will generate the key and show you the next screen.

![Tugpgp_003](https://user-images.githubusercontent.com/272303/205911781-3847bd93-c42d-475f-89e6-8bd17d8e564b.png)

If you click next, and no Yubikey is attached to the computer, it will show you the error message in red. Connect only the new Yubikey and then click next and then finally click on the "Upload" button.

![Tugpgp_004](https://user-images.githubusercontent.com/272303/205911952-a2a82060-475d-4e00-95b1-c6b4dd28bb8f.png)


![Tugpgp_005](https://user-images.githubusercontent.com/272303/205911975-057d5f06-5511-4bac-b3e8-1725eeef774e.png)

The following screen will let you know that the upload was successful. 


![Tugpgp_006](https://user-images.githubusercontent.com/272303/205912075-b4217963-16c7-493f-b6d9-f35beb91db54.png)

Next, select a directory to save the `Public` key. This file is important as you will have to use it in all the places.
![Tugpgp_007](https://user-images.githubusercontent.com/272303/205912223-80242e5a-b62d-48e3-8008-a91d52959cdb.png)

Then set the user pin (6+ characters) for daily use of the Yubikey, and then one admin pin (8+ characters).
![Tugpgp_008](https://user-images.githubusercontent.com/272303/205912330-26c93327-d3c8-400e-879f-c67ae23ff94f.png)

![Tugpgp_009](https://user-images.githubusercontent.com/272303/205912345-0bf1fec5-3fa6-4ddc-990f-efd1f0f5dc8b.png)

And then you will reach the final screen.


![Tugpgp_010](https://user-images.githubusercontent.com/272303/205912406-6372b70b-505f-47c6-8841-f001303849cb.png)

