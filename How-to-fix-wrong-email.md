13:30
Fernando Quick question related to cods, if I forgot to put my email while setting the server and getting this error:certbot: error: argument -m/--email: expected one argumenton enablehttps, is there an easy way to modify that on my server config
13:31
is not urgent tho!
13:31
zach short answer yes
13:32
you can go edit ~/.config/cods/myserver/env.sh
13:32
myserver being whatever the name of your server command is
13:32
it should look like this:

ip=123.123.123.123
user=your_username
email=you@email.com

13:32
You can either change the email or add that line if it isn't there
13:32
just make sure there's no spaces around the =
19:21
