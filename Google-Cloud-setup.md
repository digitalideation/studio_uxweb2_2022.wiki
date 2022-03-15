# Setting up your app in the Google cloud with HTTPS
These are instructions to setup your applications in the Google Cloud Compute platform.

## Dockerize your app
- [Install Docker](https://docs.docker.com/get-docker/) on your computer
- Follow [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-build-a-node-js-application-with-docker). You can skip step 1 and 2 and instead use your application. You can also skip the part about publishing to Dockerhub (step 4).
- Note that I had to change the following line in the tutorial from `COPY --chown=node:node . .` to `COPY . .` on my Windows machine.
- Make sure that the port in the Dockerfile matches your port in the node.js application and that your execute the right file in the last line.
- Inspect your images and container in VS Code with the [Docker extension](https://code.visualstudio.com/docs/containers/overview). 


Your resulting Dockefile should look something like this.
```
FROM node:lts-alpine

RUN mkdir -p /home/node/app/node_modules && chown -R node:node /home/node/app

WORKDIR /home/node/app

COPY package*.json ./

USER node

RUN npm install

COPY . .

EXPOSE 8080

CMD [ "node", "server.js" ]
```


## Setup Google Compute Engine
- You will get instructions by email from me, how to get a Google Cloud account with 25$ credit.
- Log into your account and create a VM instance (Compute engine => VM Instances => Create Instance)
- Note the monthly estimates that your instance will cost. Consider whether latency is important to your application and choose a region accordingly. I had problems running the setup on e2-micro (in the picture below) and later switched to e2-medium.
![VM configuration](/images/cloud/vm.png)

- In the firewall settings make sure to allow HTTP and HTTPS traffic.
![Firewall](/images/cloud/firewall.png)

- Add your ssh public key. Generate one if you don't have one yet needed using [these instructions](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent))
![SSH](/images/cloud/ssh.png)

- Don't forget to shut down your VM, when you are not using it. That way you can avoid unnecessary costs.

## Connect with VS Code
- Connect to your VM with SSH. VS Code provides nice tooling for that, but your free to use whatever suits you best.
- Get VS Code [remote extensions](https://code.visualstudio.com/docs/remote/remote-overview).
- Connect your VM (host) using [the instructions](https://code.visualstudio.com/docs/remote/ssh#_connect-to-a-remote-host.). Instead of a host name, you can use your public IP address. Note that this IP is likely to change any time you shut down your VM, so if you can't connect, make sure you have to correct IP.

![IP address](images/cloud/ip.png)
- If your unsure what you're username is, you can find it in your SSH key settings
![IP address](images/cloud/user.png)
- You may need to add your SSH key file to you ssh config. 

```
Host 34.116.234.56
  HostName 34.116.234.56
  User your.name
  IdentityFile C:\Users\your_user_name\.ssh\id_rsa
```



## Deploying your application to the VM and configuring HTTPS
- Open a terminal in VS code and install Docker on the VM using the [instructions for Debian](https://docs.docker.com/engine/install/debian/#install-using-the-repository).
- Allow your user to run Docker [by following these steps](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user)
- Install [Docker Compose](https://www.digitalocean.com/community/tutorials/how-to-install-docker-compose-on-ubuntu-18-04). Step 1 only.
- Follow [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-secure-a-containerized-node-js-application-with-nginx-let-s-encrypt-and-docker-compose?)
- You can skip step 1 and use your dockerized app. You may need to move it into a subfolder (it is called node_project in the tutorial). If you changed `COPY --chown=node:node . .`, you will have to bring it back to make it work on Linux. 
- You can do all file creations and edits through the VS Code UI instead of the command line if you prefer.
- Make sure you have a domain and that it points to the IP of your VM. Remember that the IP changes, every time you restart the VM.
- Step 3 in the tutorial assumes you have all you files to be served in a folder called "views". If you are still working with the socket.io tutorial code, you can let nodejs serve the index.html and you can just not bind that volume to a local path. Otherwise bind this to where your static web files are stored.
- After Step 3 you should be able to access your application under your domain name without https, for example http://chat.mariahusmann.ch. 
- In step 5, you have to add a section to the nginx-conf for the socket.io connection.
  ```
        location /socket.io/ {
                proxy_pass              http://nodejs:8080/socket.io/;
                proxy_redirect off;

                proxy_http_version      1.1;

                proxy_set_header        Upgrade                 $http_upgrade;
                proxy_set_header        Connection              "upgrade";

                proxy_set_header        Host                    $host;
                proxy_set_header        X-Real-IP               $remote_addr;
                proxy_set_header        X-Forwarded-For         $proxy_add_x_forwarded_for;
        }
    ```
- If you can't reach your application after step 5, make sure that you have mapped the https port in your docker-compose file and that your firewall allows that traffic.
- Step 6 is the automatic renewal of the certificate. You can do this optionally, if you want to keep your server running longer after the end of this class, otherwise you can skip it.
- I recommend that you push your changes to Github.
- Here's an example of a [working configuration](https://github.com/mhusm/studio_web2_2022). Keep in mind that it points to my domain name.



## Usefull docker-compose commands
- `$ docker-compose down -v` [docs](https://docs.docker.com/compose/reference/down/)
- `$ docker-compose ps` checks status
- `docker-compose up -d --force-recreate --no-deps webserver` restarts the webserver
- `$ docker-compose build --force-rm --no-cache` rebuilds from scratch, runs this command after you've taken your containers down.

## Example with a Vue frontend and a node.js server
If you have a Vue (or React etc) application, you will have an additional build step and the setup becomes slightly more complex. Jonas Wolter from the 2021 class has a nice public implementation that you can use as a reference. [Github repository](https://github.com/moonclimber1/soap-bubbles)

He has also setup an [automatic deployment](https://github.com/moonclimber1/soap-bubbles/blob/master/.github/workflows/deploy.yml) of commits from Github to the VM.
