# Downtime
To put the Manager into downtime mode, run the init script as root with the 'downtime' argument:
```
# /etc/init.d/kdm-manager downtime
```
This stops the Manager server (if it's running), kills nginx, swaps out the current `kdm-manager` symlink in `/etc/nginx/sites-enabled` for the downtime config (which redirects to static HTML page) and then restarts nginx.

# Production
To come back from downtime, do this:
```
# /etc/init.d/kdm-manager production
# /etc/init.d/kdm-manager start
```
By default, the run-mode switcher does not start the Manager server after flipping back into 'production' run mode, so you've got to do that manually.  

Until the server is started, you'll get 502's from nginx (since it will be directing traffic to a dead port).