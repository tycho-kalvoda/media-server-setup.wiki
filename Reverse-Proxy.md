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

'``
mkdir apps/nginx-proxy-manager
'``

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




