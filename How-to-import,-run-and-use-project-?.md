# Import the project
To use this project, you need to import it.
## By cloning the repository
First clone the repository locally : \
```git clone https://github.com/LEOGLLRD/Portainer-volume-helper.git``` \
or download it : [Portainer Helper](https://github.com/LEOGLLRD/portainer-volume-helper/archive/refs/heads/main.zip) 
<br>
## By using the image from Docker Hub
If you plan to use the image ```leogaillard/portainer-helper``` from Docker Hub, you just need to use it through a Docker compose file. Go to the []() section to see how to do it.

## By using a Portainer Template
_First you need to create the template, by going through **Templates > Custom > Add Custom Template**.
<br><br>
![image](https://github.com/user-attachments/assets/c78fe137-717a-42c1-b291-7fdf3bb9bd40)

Then in the **Web Editor** past the following docker compose :

```
services:
  helper:
    image: leogaillard/portainer-helper:latest
    volumes:
      - type: volume
        source: {{ VOLUME_NAME }}
        target: /volumes
        volume:
          subpath: ""
    environment:
      PYTHONUNBUFFERED: 1
    ports:
      - "0:8000"
      - "0:22"
volumes:
  {{ VOLUME_NAME }}:
    name: "{{ VOLUME_NAME }}"
    external: true
```
 
Set up the your template title with **Portainer-Helper** and description as you want, and then the docker compose variables name, description and default value in Variable definition. Set up the Access Control and then you can press Create custom template.
***
# Run the project
## From Portainer

You can create a new stack based on the **Portainer-Helper** template by going through **Templates > Custom > Portainer-Helper**.
<br><br>
<img width="547" alt="image" src="https://github.com/user-attachments/assets/a73190fb-2557-4f61-b3a3-ed0b3447ed4a" />
<br>
Set up the name of your stack, the Acces Control, and press **Deploy Stack**.

## Not from Portainer
### If you cloned the repository locally
1. With CMD go in directory ```cd /path/to/repo```
2. Modify in the **docker-compose.yml** file the volume that you want to monitor.
Here is an example of the synthax : 
 
```
services:
  service1:
    build:
      dockerfile: Dockerfile
    volumes:
      - type: volume
        source: myvolume 
        target: /path/in/container/where/volume/is/mounted
        volume:
          subpath: "/subpath/in/myvolume"
volumes:
  myvolume:
    name: "myvolume"
    external: true
```
3. Run ```docker-compose up```

### If you want to use the Docker Hub image
1. In a new directory create the ```docker-compose.yml``` file.
2. Past in the following content : 
```
services:
  helper:
    image: leogaillard/portainer-helper:latest
    volumes:
      - type: volume
        source: your-volume
        target: /volumes
        volume:
          subpath: ""
    environment:
      PYTHONUNBUFFERED: 1
    ports:
      - "0:8000"
      - "0:22"
volumes:
  shared-volume:
    name: "your-volume"
    external: true
```
3. Change the "**your-volume**" value with the volume you want to use. (You can refer to the example given in the [Previous Section](#if-you-cloned-the-repository-locally).

4. Run ```docker-compose up```
***
# How to use 
## Find the ports
### Not from Portainer 
Once your container is running you need to find the mapped ports. 
In order to find them, you can get them with the command : ```docker port <container-name>```
You should get an answer like : 
<br>
```
22/tcp -> IPADDRESS:<SSH-PORT>
8000/tcp -> IPADDRESS:<DJANGO-PORT>
```
### From Portainer
In Portainer, the mapped ports can be found on the Stack page.
<br>
To get into it go to **Stacks**, and click on your stack's name.
You should get a page like this : (it may be a bit different depending on the version you use)
<br><br>
![image](https://github.com/user-attachments/assets/4f190b02-2800-4ab8-8d7e-1293daef9a2b)
You can find the mapped ports in the **Published Ports** column.

## Connection
To connect to your Toolbox you just need to past the address corresponding to the 8000 port in your web browser. 
<br>
You should get this page : 
<br>
<img width="1258" alt="image" src="https://github.com/user-attachments/assets/2d8a34dd-d685-40a5-a23a-e2ceee89c13e" />

It's the securised connection page. It's waiting for a SSH Private Key file. Your private key can be found at the root of the mounted volume path. \
It's named "**.dockerToolboxKey**". This file is used to connect to the main page of your Toolbox, and as a private key of the SSH server running in the same container. <br> <br>
**THIS KEY IS PRIVATE, AND YOU MUST NOT SHARE IT TO OTHER PEOPLE, OR AT LEAST PEOPLE YOU TRUST !**

Once you enquire your private key you should get this page : 
<br><br>
<img width="1259" alt="image" src="https://github.com/user-attachments/assets/03b7067e-a3a1-4eaa-9755-aa175b38e035" />
And you can now start to use your Toolbox ! Please refer to the []() section to see what you can do with this Toolbox.