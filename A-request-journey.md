# Introduction

This document's goal is to help you understand the inner workings of the codebase by explaining what happens when a request is sent to https://c0d3.com. 

# [https://c0d3.com/](https://c0d3.com/)

1. When you type https://c0d3.com/ (notice how `www` is not in the url) in your browser and hit enter, DNS resolution will resolve to our [Digital Ocean](https://www.digitalocean.com/) application server, the same one that hosts our curriculum's demo apps. The request will be sent there
    * Our application server's [caprover application](https://github.com/garageScript/c0d3-app/wiki/Deploying-Apps-to-Our-CapRover-Server#proxied-by-caprover) has an nginx redirection (if you login to caprover, the redirection application is called **redirect-to-www**) to send back a `301` HTTP response code for https://www.c0d3.com.
2. Browser sends a request to https://www.c0d3.com (notice the `www` in the url). DNS resolution for this url will resolve to a server owned by [Vercel](https://vercel.com/), and the request will be sent to the vercel instance that hosts our application.
