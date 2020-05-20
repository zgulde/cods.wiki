```
The authenticity of host '159.89.149.161 (159.89.149.161)' can't be established.
ECDSA key fingerprint is SHA256:hRpWyr5+KoutHkYE14U8vwwnh+L5rgFJflH84Q2zqpo.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '159.89.149.161' (ECDSA) to the list of known hosts.
root@159.89.149.161: Permission denied (publickey).
Error: Cannot login to 159.89.149.161!
Make sure:
  - The ip address is correct
  - Your public key is on the server
  - The server is "fresh" (not setup manually or by another tool)
and try again.
```

this is one problem I ran into last night

I might try re-creating the droplet, and making sure the right ssh key is on the droplet

That is, go to the create droplet session, and try re-adding the ssh key

In more detail:

1. In the "Authentication" section when creating a new droplet, after you've selected all the other options
2. Click "new SSH key"
3. Run `cat ~/.ssh/id_rsa.pub | pbcopy` to put your public key on your clipboard, then paste it into the textarea on digital ocean
4. If you get an error message that says the key is already there, that's fine. If you don't, that means we didn't have the right ssh key registered. Most importantly (I say this because I've made this mistake too many times myself) **make sure you check the checkbox next to the name of your ssh key**

Then do the `cods init` again

it's external to cods. When you spin up a server with your ssh key on it, you should be able to log in to the server by running something like:

    ssh root@IP_ADDRESS

If you can't do that, you can't get in to the server and setup anything else

You might try that command above just by itself, if you get a permission denied error, then something went wronging with wiring the ssh key up to the droplet
