## Prerequisites
* A server running Ubuntu 20.04
* Root access to the server and a sudo, non-root account
* Installation of [myProxy](https://github.com/garageScript/myProxy)
* A fully registered domain name to host code-server, pointed to your server. You can get one for free [here](https://www.freenom.com/en/index.html?lang=en)

## Step 1: Installing code-server
* Create a directory called code-server `mkdir code-server`
* Switch to this directory `cd code-server`
* You’ll need to head over to the [Github releases](https://github.com/cdr/code-server/releases/tag/v3.6.0) page of code-server and pick the latest Linux build (the file will contain ‘linux’ in its name)
* At the time of writing this document, the version is `3.6.0`, that's the one I will be using for testing these steps
* Download it using `wget https://github.com/cdr/code-server/releases/download/v3.6.0/code-server-3.6.0-linux-amd64.tar.gz`