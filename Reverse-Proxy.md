Remote Proxy Setup

Domain name (if you wanted to temporarily use mine for setup that works too, just let me know)

I use porkbun.com

domain can pretty much be whatever you want. cheapest etc (.com, .net, .dev, etc)

register it

On your NAS 

Control Panel -> Terminal -> Enable SSH

<img width="1202" height="799" alt="image" src="https://github.com/user-attachments/assets/d937ed95-8145-460f-9513-41ccf0e57257" />

It may give a warning, select Enable

Set "Set Shutdown Automatically" to something like 30 minutes

Click Apply

On windows/Mac

Go to terminal or command line

```
ssh {nas username}@{nas ip address}
```

enter password for your nas

cd into your docker directory (this may be different on your NAS
```
cd /volume2/docker/
```

If you need to can find it in Files -> Shared Folder -> right click docker -> properties

<img width="1178" height="529" alt="image" src="https://github.com/user-attachments/assets/d31ea9d8-d33e-4d7b-a27c-14b058c737b4" />


Make directories for application

```
mkdir apps/nginx-proxy-manager
```

cd into that directory

```
mkdir apps/nginx-proxy-manager
```

open file 'docker-compose.yml' in nano

```
nano docker-compose.yml
```

paste this into the editor 

```
services:
  app:
    image: 'jc21/nginx-proxy-manager:latest'
    restart: unless-stopped
    ports:
      # These ports are in format <host-port>:<container-port>
      - '80:80' # Public HTTP Port
      - '443:443' # Public HTTPS Port
      - '81:81' # Admin Web Port
      # Add any other Stream port you want to expose
      # - '21:21' # FTP
    environment:
      # Postgres parameters:
      DB_POSTGRES_HOST: 'db'
      DB_POSTGRES_PORT: '5432'
      DB_POSTGRES_USER: 'npm'
      DB_POSTGRES_PASSWORD: 'npmpass'
      DB_POSTGRES_NAME: 'npm'
      # Uncomment this if IPv6 is not enabled on your host
      # DISABLE_IPV6: 'true'
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
    depends_on:
      - db

  db:
    image: postgres:latest
    environment:
      POSTGRES_USER: 'npm'
      POSTGRES_PASSWORD: 'npmpass'
      POSTGRES_DB: 'npm'
    volumes:
      - ./postgres:/var/lib/postgresql/data
```

Ctrl-o Enter to save

Ctrl-x to exit

start docker docker compose

```
sudo docker compose up -d
```

You will have to enter your password for sudo mode

It will go fetch the images and start them up

Back in the NAS UI

Control Panel -> Device Connection -> Portal Settings

Disable auto redirect on the NAS for ports 80/443

Apply Changes

<img width="1202" height="806" alt="image" src="https://github.com/user-attachments/assets/f217d8f9-272a-4bd5-992c-b785bc0a546f" />

In a browser on your computer you should be able to go to 

http://{nas ip address}:80

you should see this 

<img width="1624" height="588" alt="image" src="https://github.com/user-attachments/assets/40f56ea8-b478-432d-b861-dbc6120a17b9" />

now browse to 
http://{nas ip address}:81

Should be a login screen

Email : admin@example.com

Password : changeme

It will ask you to change login credentials

On your Router (if you need help here just let me know)

Setup port forwarding 

80 -> {nas ip} port 80

443 -> {nas ip} port 443

for domain if you setup with porkbun.com

Account -> Domain Management

<img width="303" height="284" alt="image" src="https://github.com/user-attachments/assets/3c631d62-1258-4f54-8d51-638145e9c995" />


under domain name select DNS

<img width="1348" height="441" alt="image" src="https://github.com/user-attachments/assets/82a7ca12-b125-4e6c-b00d-7f8d8641063e" />

Type : A - Address Record

Host (whatever subdomain name you want - jellyfin is set here)

Answer/Value - your public ip address

can find at https://www.whatismyip.com/


Click "Add"

<img width="877" height="823" alt="image" src="https://github.com/user-attachments/assets/3038f5b2-708c-4517-b820-c9140ac54dde" />

In NAS UI open jellyfin

<img width="353" height="137" alt="image" src="https://github.com/user-attachments/assets/56cc8ff8-449c-4243-b401-555f01b454a8" />

get the port number (should be 8899 i believe)

In the Nginx Proxy Manager 

Hosts -> Add Proxy Hosts

"New Proxy Host"

domain names -> what you created on porkbun.com (in my case jellyfin.kalvoda.com)

scheme - http

forward hostname/IP - {nas ip address}

Forward Port - 8899 (or from above if different)

<img width="817" height="624" alt="image" src="https://github.com/user-attachments/assets/14ebe8a7-33b7-4219-9dbd-d083c5a13031" />


-> SSL Tab

SSL Cert -> Request a new SSL Certificate

Force SSL

HTTP/2 Support

Your email address

and "I agree"

<img width="662" height="655" alt="image" src="https://github.com/user-attachments/assets/883cbb60-b7a5-4d08-a8d9-0ebc1ed69112" />


Click save .. might take a few seconds or so


You should now be able to access via browser 

https://{subdomain.domain.blah} 

so in my example

https://jellyfin.kalvoda.com

If that all worked Success!! if not let me know what happened lol
