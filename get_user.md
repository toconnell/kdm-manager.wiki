It is possible to pull down all data (in python pickle form) for a given user via CLI (e.g. using `curl`). Among other things, this requires an admin key in the `settings_private.cfg` file. 

After a fresh install, `v1/settings_private.cfg` should look like this:

```
[admin]
admin_key   = SET THIS TO A SECURE, UNIQUE VALUE IF RUNNING IN PRODUCTION

[smtp]
host        = smtp.gmail.com
pass        = SMTPPASSWORD
name        = sysadminemail@whatever.com
name_pretty = KDM-Manager Administrator
no-reply    = noreply@whatever.com
```

In order to run `get_user`, follow these steps:

1. On the server, change the `admin_key` value to something that can go nicely in a parameter string (I like to use a 12 character, random string).
1. Get the user's ID, which is the bson-style Object ID of the user.
1. From the client, make sure you've got `curl` installed, and then do this:

```
$ curl kdm-manager.com/get_user?admin_key=YOURADMINKEY\&u_id=57b79ccc421aa927c48aaaaa > user_data.pickle
```