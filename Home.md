# Setup for Nextcloud + NGINX + Ubuntu
This is the setup I currently use, it should be pretty generic across all stacks, so you can modify pieces of this tutorial to fit yours.

I reccommend you install `qrencode` for this tutorial, but it's not required.

I assume you've downloaded or compiled the server and have put it in a location readable by your web user (`www-data` on Ubuntu).

First you'll wanna run the setup function of the program on your server. I use these parameters.
```
./fittotrack-sync setup
Bind address: unix:///var/run/fittotrack.sock
Unix Socket Permissions: 770
GPX Backup Location: [NEXTCLOUD DATA DIR]/[NEXTCLOUD USERNAME]/files/FitToTrack/gpx
ftb Backup Location: [NEXTCLOUD DATA DIR]/[NEXTCLOUD USERNAME]/files/FitToTrack/ftb
Server Domain Name/IP Address: https://yourserver.com
```
Make sure that the folders aleady exist for the GPX and ftb backup locations. For Nextcloud users create these folders in the Web UI or anoher client before continuing.

After the setup finishes (assuming you've installed `qrencode`) you will see 2 QR codes with associated URLs. These will be put into your FitToTrack app's backup settings, so make sure you can find them later.

Now you'll want to make sure that if you're using a unix socket, that the server can actually write to where you want the unix socket to be
```
sudo mkdir -p /var/run/fittotrack
sudo chown -R www-data:www-data /var/run/fittotrack
```
From here you can create a systemd service to run the server from using `sudo systemctl edit --full --force fittotrack`
```
[Unit]
Description=FitToTrack Sync Server
After=network.target

[Service]
Type=simple
User=www-data
Group=www-data
WorkingDirectory=[SERVER LOCATION]
Restart=on-failure
RestartSec=10

ExecStart=[SERVER LOCATION]/fittotrack-sync

[Install]
WantedBy=multi-user.target
```
Make sure to replace where it says [SERVER LOCATION] to where you first ran the setup. The server's working directory should have a `config.toml` at it's root which was created during setup.

For Nextcloud users, you should add this line to `config.toml`
```
command = "php /var/www/nextcloud/occ files:scan -q -n -p /[NEXTCLOUD USERNAME]/files/FitToTrack"
```
This command will run every time the server updates or uploads a new file.

From here you can finally start the server
```
sudo systemctl enable --now fittotrack
```
Now it's time to configure your reverse proxy if you have one, in this case NGINX. If you've set up your Nextcloud server under NGINX, you should just be able to add this inside the server directive
```nginx
location ~ ^(/ftb|/gpx) {
    # note: do not add a path (even a single /) after the port in `proxy_pass`,
    # otherwise nginx will canonicalise the URI and cause signature verification
    # errors.
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Host $host;
    proxy_pass http://unix:/var/run/fittotrack/fittotrack.socket;
}
```
Now reload NGINX
```
sudo systemctl reload nginx
```
Now you can setup the FitToTrack app
1. Scan the top QR Code from the setup and copy it to your clipboard
2. Go to Settings>Database>Workout GPX exports
3. Click the + button then HTTP POST request
4. Paste the URL into the address bar and press okay
5. Scan the bottom QR Code from the setup and copy it to your clipboard
6. Go to Settings>Database>Automatic app backups
7. Click the + button then HTTP POST request
8. Paste the URL into the address bar and press okay
```
The setup is finally complete, inside the FitToTrack/ftb folder you should see backup.ftb in it as recently uploaded, and when recording a new workout GPX files should automatically appear in the FitToTrack/gpx folder!