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
### If you cloned the repository locally : 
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

### If you want to use the Docker Hub image :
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
3. Change the "**your-volume**" value with the volume you want to use. (You can refer to the example given in the [Previous Section](###if-you-want-use-the-docker-hub-image).


***
# How to use 