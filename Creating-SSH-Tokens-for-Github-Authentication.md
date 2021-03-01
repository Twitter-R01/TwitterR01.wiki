As of August 2021, Github is removing the ability to perform basic authentication using a password to Git. This means that users will need to set up SSH tokens for Git authentication _for every computer they use_. In our case, this means we will need an SSH key for Bridges2 as well as any personal computer you use to work on the Twitter-R01 codebase. The steps for generating and registering SSH keys to your account for the Bridges2 environment is as follows: 

1. Open the terminal for Bridges2 (both ssh from your personal terminal or access through ondemand.bridges2.psc.edu is fine)
2. $ ssh-keygen -t rsa -b 4096 -C "your_github_email@example.com" (include the quotes)
3. When prompted to "Enter a file in which to save the key", press Enter. 
4. Enter a secure passphrase 
5. Add the SSH key to the ssh-agent:
   * $ eval "$(ssh-agent)"
   * $ ssh-add ~/.ssh/id_ed25519
6. Add the SSH key to your Github Account 
   * Copy the SSH public key to your clipboard (you will most likely have to $cd .ssh to find the .pub file) 
   * In your Github account settings, find the tab for SSH and GPG keys
   * Click add New SSH
   * Paste the SSH public key into the key box
   * Add a title for the SSH key (ex., Bridges2 SSH Key)
   * Click Add SSH Key

You should now be able to authenticate to Github with this key automatically (without any input if you did not use a passphrase).
