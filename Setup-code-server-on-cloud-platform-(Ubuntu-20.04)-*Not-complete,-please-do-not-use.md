## Prerequisites
* A server running Ubuntu 20.04 with at least 2GB of ram
* Root access to the server and a sudo, non-root account
* Installation of `nginx`, (Step 0 :smile:)
* A fully registered domain name to host code-server, pointed to your server. You can get one for free [here](https://www.freenom.com/en/index.html?lang=en)

## Step 0: Installing Nginx :fast_forward: [Detailed Explanation Here](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-20-04)
* First update: `sudo apt update`
* Then install nginx: `sudo apt install nginx`
* Enable firewall: `sudo ufw enable`
* Allow traffic only on Port 80: `sudo ufw allow 'Nginx HTTP'`
* Verify the change `sudo ufw status`
* You should get something similar:
```
Output
Status: active

To                         Action      From
--                         ------      ---- 
Nginx HTTP                 ALLOW       Anywhere                  
Nginx HTTP (v6)            ALLOW       Anywhere (v6)

```


## Step 1: Installing code-server :fast_forward: [Detailed Explanation Here](https://www.digitalocean.com/community/tutorials/how-to-set-up-the-code-server-cloud-ide-platform-on-ubuntu-20-04)
* Create a directory called code-server `mkdir code-server`
* Switch to this directory `cd code-server`
* You’ll need to head over to the [Github releases](https://github.com/cdr/code-server/releases/tag/v3.6.0) page of code-server and pick the latest Linux build (the file will contain ‘linux’ in its name)
* At the time of writing this document, the version is `3.6.0`, that's the one I will be using for testing these steps
* Download it using `wget https://github.com/cdr/code-server/releases/download/v3.6.0/code-server-3.6.0-linux-amd64.tar.gz`
* Then, unpack the archive by running: `tar -xzvf code-server-3.6.0-linux-amd64.tar.gz`
* If all went well, you will see a folder named `code-server-3.6.0-linux-amd64`, or a similar one depending on your version
* Now copy this folder into `/usr/lib/code-server` so that you can access it system wide: `sudo cp -r code-server-3.6.0-linux-amd64 /usr/lib/code-server`. Be mindful of your code-server `version`
* Then, create a symbolic link at `/usr/bin/code-server`, pointing to the code-server executable: `ln -s /usr/lib/code-server/bin/code-server /usr/bin/code-server`
* Next, create a folder for code-server, where it will store user data: `mkdir /var/lib/code-server`

## Step 2: Creating a `systemmd` service
* Creating a `sytemmd` service will keep code-server running at all times
* You will store the service configuration in `code-server.service` file inside the `/lib/systemd/system`: `sudo vim /lib/systemd/system/code-server.service`
* Add the following lines
```
[Unit]
Description=code-server
After=nginx.service

[Service]
Type=simple
Environment=PASSWORD=your_password
ExecStart=/usr/bin/code-server --bind-addr 127.0.0.1:8080 --user-data-dir /var/lib/code-server --auth password
Restart=always

[Install]
WantedBy=multi-user.target
```
* Remember to replace `your_password`
