If you plan to run the Manager in any kind of production context, e.g. where you'll need to send password reset emails or do batch operations on users via the REST API (e.g. get_user, etc.), you'll need to create a file called 'settings_private.cfg' in the project root directory.

settings_private.cfg should look like this:
```
[admin]
key         = <your secret admin key here>

[smtp]
host        = <SMTP host here, e.g. smtp.whatever.com>
name        = <SMTP user email address, e.g. admin@whatever.com>
name_pretty = <SMTP user pretty name for subject line>
pass        = <SMTP user password here>
no-reply    = <no-reply email address, e.g. noreply@kdm-manager.com>
```

Finally, the manager should run perfectly fine without this file, but if you experience tracebacks that point in the direction of these settings, just create the file and populate it with dummy info and that should get you back up and running.

(Let me know if that happens, though, because that's a bug.)