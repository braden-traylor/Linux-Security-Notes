# SSH Key Authentication

Learned this concept through OverTheWire Bandit.

In the earlier levels, you use a password to log in as the user for a given level. For example, in level 2 you navigate through directories under the user bandit2 
to find a file containing the password for level 3. Once the password is found, you exit the server, request access to the server under the next user 
(in this case bandit3), enter the password found in level 2, rinse and repeat. However, the levels get increasingly difficult and introduce more concepts. One of
these concepts introduced is SSH Key Authentication.

Essentially, this replaces typing a password to login with a key pair. The server holds the public key and I use (or in this case find) my private key to 
authenticate. SSH proves I have the key without sending it.

- `ssh -i privkey.key user@host -p port`: this tells SSH which identity file to use
- `chmod 600 privkey.key`: this ensures I am the only one with access to the key file. Learned this when I had to create a temp directory and copy a key with poor privilege
  management into a new file that I owned which allowed me to change the permissions to 600. SSH will refuse the private key file if others can access it.
- `scp -P port user@host:/path/to/file destination`: this allows me to copy the contents of a given file to a copy of the file stored on my VM.
  First time I used this was when I couldn't use localhost to access the next user login and had to get a copy of the key from the server to my VM.
- `ssh user@host -p port cat file.txt`: an example of how SSH can also run a command and exit without opening an interactive shell. This is how it is used in automation.
  Learned this through one of the bandit levels in which the .bashrc file for that user was changed so you are removed from the server as soon as you login.
