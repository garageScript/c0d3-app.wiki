# Background

We maintain a Digital Ocean server to deploy different services app and our database on. Everything that we don't on Vercel. The various apps on this server were either managed or proxied by myProxy. myProxy wasn't an ideal experience and so we decided to replace it with [CapRover](https://caprover.com/). CapRover manages deployment and containerization for apps while providing a better development experience and features like automatic ssl management.

# Usage

**Relevant URL and credentials** for the CapRover dashboard and admin controls are available with engineering channel

Deploying new apps on the server can be performed in the following ways:
- [As a docker image (recommended)](#deploying-as-a-docker-image)
- [OneClick Apps](#oneclick-apps)
- [Proxied by CapRover](#proxied-by-caprover)

## Deploying as a Docker image
### Steps
1. Dockerize App
2. Create an App on CapRover
3. Create a GitHub workflow

#### 1. Dockerize App
Create a Dockerfile for your app. https://github.com/garageScript/c0d3-js5/blob/prod/Dockerfile is a sample file you can for node apps using yarn.
Optionally add a .dockerignore file to prevent unnecessary files from being included in the image, like https://github.com/garageScript/c0d3-js5/blob/prod/.dockerignore

***

#### 2. Create an App on CapRover
- Name and create your app 

![image](https://user-images.githubusercontent.com/20666236/122804933-16b1e380-d2e6-11eb-9263-79aecfd6347f.png)
- Open the app's details

![image](https://user-images.githubusercontent.com/20666236/122805030-347f4880-d2e6-11eb-9f0e-b226f4bd5d7b.png)

- Enable https and websocket support as required.
- If your app needs some environment variables, add them in the App Configs tab

***

#### 3. Create a GitHub Workflow

- In your app's GitHub repo, Setup a new workflow.

![image](https://user-images.githubusercontent.com/20666236/122807225-ecadf080-d2e8-11eb-8366-542a8c4d9e57.png)

- You can use this as a template workflow and add things as required https://github.com/jasirzaeem/caprover-deploy#example-workflow
```yaml
name: 'Deploy to Caprover'

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  caprover-deploy:
    runs-on: ubuntu-latest
    steps:
      # Checking out to the correct repo is required  
      - name: Checkout Repository
        uses: actions/checkout@v2
      - name: Deploy to Caprover
        uses: JasirZaeem/caprover-deploy@v1
        with:
          token: ${{secrets.GITHUB_TOKEN}}
          server: ${{secrets.CAPROVER_URL}}
          password: ${{secrets.CAPROVER_PASSWORD}}
          app: "example-app"
```

`GITHUB_TOKEN` is an Environment Variable built into GitHub actions, `CAPROVER_URL` is already set in the garageScript organisation, if working on a repo on your personal profile you will have to add it, same for `CAPROVER_PASSWORD`

- Create a pull request with your new workflow, merge it or do it after approval if required, the setups before this must've all been done before you merge it

![image](https://user-images.githubusercontent.com/20666236/122809395-b1f98780-d2eb-11eb-9cb8-7ab4ef4d0b2d.png)`

You are good to go! Your app will now be deployed on [your-app-name].c0d3.com .
This is a one time task, All further commits will automatically be built and deployed from here on.

***

## OneClick Apps

CapRover maintains a collection of OneClick apps, if the app you want to deploy is an existing app you can use this method to deploy it. https://caprover.com/docs/one-click-apps.html

![image](https://user-images.githubusercontent.com/20666236/122810138-9fcc1900-d2ec-11eb-8e17-a0706e718e81.png)

Name and select the app you want and input the required configurations.

## Proxied by CapRover

You can use this method for apps already running on the server or ones you wish to deploy outside caprover.
- Deploy your app as you would on the server and make note of it's localhost PORT.
- Once done create a new OneClick app using the Nginx Reverse Proxy image

![image](https://user-images.githubusercontent.com/20666236/122810607-2d0f6d80-d2ed-11eb-906e-f1e05bd7009a.png)

- Enter the app name and the upstream address of your app. For apps running on the server the upstream address is of the form `https://172.17.0.1:PORT` where `PORT` should be replaced with your id you applications port.

![image](https://user-images.githubusercontent.com/20666236/122810848-72cc3600-d2ed-11eb-85e9-35f2bcf5ab03.png)