# Welcome to the Portainer Helper Wiki !
This project seeks to simplify the use of Portainer in specific scenarios. Portainer introduces abstraction layers for Docker, enhancing security and usability, particularly for beginners. However, it also removes certain functionalities that were highly useful in Docker Desktop. With this in mind, the project's primary goal is to restore some of these missing features. The goal now is to incorporate as many useful tools as possible into this Toolbox.

# Volume files manager
This is the main functionnality of this project. It is a file manager for the file inside the volume. <br>
It provides upload and download functionnality. The idea is to partition your volume for your different projects, in different folders for each project. With this idea, at the root of the volume, the Toolbox allows you only to create folders. Moreover, as in some OS, all the files and folders starting with "." are not displayed.
<br><br> 
You can create a folder at the root with a given name, with the following button :
<br><br>
<img width="810" alt="image" src="https://github.com/user-attachments/assets/f6adb6ad-61a6-40c8-bff4-a5a473759d95" />

## Folder functionnalities
For each folder by clicking the "..." button you can access different functionnalities in the following order : 
1. Create a subfolder
2. Upload a file
3. Download the folder as .zip (Folder max size is 10Mo)
4. Download the folder as .tar.gz (Folder max size is 30Mo)
5. Delete the folder

<img width="623" alt="image" src="https://github.com/user-attachments/assets/edb73f58-75b6-43d1-bc53-188c9f3d5c97" />

## File functionnalities

For each file by clicking the "..." button you can access different functionnalities in the following order :

1. Download the file
2. Edit it (Not displayed on several extension like .pdf, .zip, .tar.gz, ...)
2. Extract if file is a .zip or .tar.gz file
3. Delete the file

<img width="619" alt="image" src="https://github.com/user-attachments/assets/a5662c18-c12d-4bd2-a092-45d8bca39d7f" />

<img width="619" alt="image" src="https://github.com/user-attachments/assets/295aa1a1-05ed-49d3-82ca-235fb3e681a5" />

## Move item
You can easily move files and folders by simply dragging and dropping them into a different folder.

# SSH Server
The Toolbox provide a SSH server. To connect in SSH to this server you must use the private key provide at the root of the mounted volume.
To connect you need the host address and the mapped SSH port. Both of them can be found in Portainer in the **Published Ports** column corresponding to the Toolbox container. 
<br>
If you don't use Portainer you can find them with ```docker port <container-name>```.
<br>
It should return something like this : 
<br>
22/tcp -> [host-address]:[SSH-PORT] <br>
8000/tcp -> [host-address]:[DJANGO-PORT]
