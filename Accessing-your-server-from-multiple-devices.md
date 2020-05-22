## Different device access with `cods`

If you have a server setup with `cods`, you can run the commands below:

```
curl https://github.com/USERNAME.keys > ~/my_public_keys.pub
myserver addkey -f ~/my_public_keys.pub
```

Replacing `USERNAME` with your github username. This will authorize any public
keys you have setup on your github account to be able to login to your cloud
server as well.

If you wish to interact with your server using `cods` from another machine (for
example, you setup the `myserver` command on your laptop and want to also setup
the `myserver` command for your desktop), after running the commands above on
the computer that setup the server, run the command below from the other device:

```
cods add myserver
```

You'll be prompted for the server's ip address and your username on the server,
and then the other device will have a `myserver` command ready to go!

## Under the hood

The public keys that are allowed to ssh into the server as an account are stored
in that user's home directory under `~/.ssh/authorized_keys`. The `cods` tool is
appending to that file for you.
