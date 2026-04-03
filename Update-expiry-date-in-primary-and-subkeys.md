## New Tugpgp feature


Start the application and then click on the "Calendar" icon in left hand side.

<img width="1076" height="820" alt="Screenshot From 2026-04-03 13-32-24" src="https://github.com/user-attachments/assets/2a7a1e62-0852-49a4-bf10-8e04a8ca0d33" />

In the next screen select your OpenPGP public key (you don't need to do this for ssh key) and a new date for expiry.

<img width="1076" height="820" alt="Screenshot From 2026-04-03 13-32-49" src="https://github.com/user-attachments/assets/13d3b553-8118-4e32-bcd4-908aebc809e5" />

Next screen is to verify all the key details, connect the Yubikey and type in the regular  user pin, click on update and make sure to keep touching the Yubikey when it flashes. 

<img width="1076" height="820" alt="Screenshot From 2026-04-03 13-33-02" src="https://github.com/user-attachments/assets/423d97ca-573f-4db6-aab1-1ca8ff2ffb26" />

In the final screen you can see the updated key is saved. You can now import it in your `GnuPG` installation.


<img width="1076" height="820" alt="Screenshot From 2026-04-03 13-33-24" src="https://github.com/user-attachments/assets/c22bfce4-ef84-434b-bf28-175453f95da9" />



## Command line method

First create a virtual environment. You will need Python version `3.13` or below.

You will need Johnnycanencrypt `0.17.0` or newer. 


```sh
git clone https://github.com/SUNET/tugpgp
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install johnnycanencrypt packaging
cd scripts
```


Have your public key in the same directory you are working on, say `252B343A7538A684DE2659BBAAC5B45BE25E88D2.pub` and then run the `update_expiry.py` with the pub file as argument.

```sh
./update_expiry.py 252B343A7538A684DE2659BBAAC5B45BE25E88D2.pub 
Primary key 252B343A7538A684DE2659BBAAC5B45BE25E88D2
Key expiring on: 2025-10-04 13:40:10
Subkey: A3739360BCFB5683A07209363D9486CA1EBB91AD expiring on: 2025-10-04 13:40:10 of type: encryption
Subkey: E09E5D028DB93196E2FC0CC3E5E57A0FE60E0963 expiring on: 2025-10-04 13:40:10 of type: authentication
If all looks good, entter YES : YES

Enter new expiry date YYYY-MM-DD: 2027-01-02
Now connect the Yubikey and make sure you have only one Yubikey inserted. Press Enter when ready.
Enter your Yubikey PIN: 
First we will have update the primary key's expiry date. Touch the Yubikey when flashing.
Now we will update the subkeys' expiry dates. Touch the Yubikey when flashing.
Now saving the data.
Updated key saved as updated_252B343A7538A684DE2659BBAAC5B45BE25E88D2.pub
```

After this you will have import the updated key to your `GPG`. 

`$ gpg --import updated_252B343A7538A684DE2659BBAAC5B45BE25E88D2.pub `

## In case of following error

```
If all looks good, enter YES : YES

Enter new expiry date YYYY-MM-DD: 2026-12-30
Now connect the Yubikey and make sure you have only one Yubikey inserted. Press Enter when ready.
Enter your Yubikey PIN: 
First we will have update the primary key's expiry date. Touch the Yubikey when flashing.
Traceback (most recent call last):
  File "./update_expiry.py", line 50, in <module>
    updated_data_with_primary_key = rjce.update_primary_expiry_on_card(olddata, new_expiry_in_future, PIN)
johnnycanencrypt.CryptoError: Failed to connect to the card: The smart card cannot be accessed because of other connections outstanding
```

^^ the above error happens as `gpg` command creates a connection and does not release it. So you will have to disconnect the Yubikey from your system and then reconnect and try again.
