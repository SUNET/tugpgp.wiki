First create a virtual environment.

```sh
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install johnnycanencrypt
```

Check the at least `v0.15.0` or greater is installed.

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
