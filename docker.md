Docker 
Email id : [rahuldicholkar13@gmail.com](mailto:rahuldicholkar13@gmail.com)
Password : 
Username : dicholkarrahul


Dockers are used to develop , ship and run applications within lightweight  and standardized computers.

A container is basically a package of applications and its dependencies .



So docker came into existence because applications running on one os are unable to run on other os due to different dependencies.
As a result the application and its dependencies are packaged into containers and are moved to production servers. 

Advantages of having containers 
No need to install the dependencies on different machines manually 

Properties of containers 
Portable : containers can be shared with different operating systems.
Lightweight : containers use less resources and  are deployment is faster as compared to virtual machines . the size of docker containers are smaller ( in mbs) as compared to that of virtual machines ( gbs) 

 			Docker image 
Docker image is an executable file 
Docker image contains set of instructions to create docker containers 
So docker image can create multiple containers 

Docker image is a static image or a snapshot 
Containers are actual instances that use up computer resources and space.

So when a docker image is shared from one machine to another, the docker image is shared and not the containers. 
Docker then creates new containers in the new machine. 

Dockerhub 
All the public files of docker are stored in dockerhub. 
All the public docker images are found in dockerhub

Cmds 

Docker pull hello-world

Breakup  of the cmd 

Docker pull :- primary command of docker that retrieves images from docker registry 

Hello-world :- specific image that needs to be retrieved from the docker registry. 

2. Docker images 

Used to check the types of images we have. 

3.  docker images -a 

Used to view all the images in docker 

4. Docker ps 
Cmd is used to check which image is in running state. 

Difference between docker run and docker start command
When docker run is executed, new container is created 
When docker start is executed, existing container is in running state. 

5. Docker start ubuntu ( docker id or name ) 
User to start the image 

 Containers needs to be deleted first before deleting their images 

To delete a container 
6. Docker rm container id
Docker container will be removed 
This can be verified by entering command docker ps -a 

To remove image 
7. Docker rmi hello-world
The image will be deleted

To pull specific version of an image 
8. Docker pull mysql:8.0 
 
So using both the images ( latest version of an application and the different version ) two different containers can be created each having different versions of the image and different applications can be made to run in each container having different versions of images.
 
ex





Docker has 4 layers  
 The base layer has os such as linux 
Base layer , layer 1, and layer 2 cannot be changed by the user. Only the container layer can be changed to build containers. 


			Linux with guruji 

So we are learning about containers   provided by docker. 

Difference between virtual machine and container 

Both servers have the same purpose of virtualization but virtual machines virtualize the entire hardware, including the operating system. Containers use the host os, kernel and resources making them lightweight and efficient. 
 
Benefits of container 

We can deploy multiple software inside a single os 
Container isolates the env between the softwares 
It creates a separate library/ binary/ config file of any software. 
Whenever a container is deleted it does not affect the configuration with its kernel or os. 
Software migration is much easier migrating from one company to another. So ready to images ( combinations or apps and its dependencies ) can be easily migrated.
Infrastructure cost is reduced as physical servers are reduced

Container architecture
Container registry server : server where all images are stored. 

There are two types of server 
Public / community : ex docker hub, [redjat.com](http://redjat.com/), gcr.io 
Private registry : 

A container is a set of namespace 
Namespace such as vnic, ip address , filesystem, mount point, 
So when a container is created in docker it creates its own virtual nic card , virtual ip address , mount point, filesystem.


Cgroup : it is a service in os which limits the usage of ram and cpu usage by a container

Container runtime plugin : it is a plugin that allows Kubernetes to interact with various container runtimes. 

Some of the runtimes are 
Dockerd , containerd and cri-o ( latest runtime ) 

All the process of creation of container and managing the same 


Images and containers basic commands 

Docker images  
Shows the images in the docker 

Docker pull nginx 
By default it pulls latest images from dockerhub ( [docker.io](http://dicker.io/) is the registry) 

The command can also be written as docker pull [docker.io/nginx](http://docker.io/nginx)

Pulls the image nginx from dockerhub ( default) 
To pull a specific version of an image  use the command 
Docker pull nginx:1.17 

To search the version on redhat of an specific application then use the command
Docker search [registry.access.redhat.com/nginx](http://registry.access.redhat.com/nginx)


To search from docker hub  use the command 

Docker search [docker.io/nginx](http://docker.io/nginx)

To pull the image from [redhat.com](http://redhat.com/) page use the command 

Docker pull [registry.access.redhat.com/ubi8/nginx-120](http://registry.access.redhat.com/ubi8/nginx-120)

Docker images can be renamed if their names are to lengthly. 

Docker tag image id(old) newname:tag


Before 

After

So the image can be called using the old lengthy name or by new name or by image id as well. 

Image id cannot be changed 

Note : although os is not present in the docker, minor footprints  of os are present in docker.

Images are of two types 
Raw image 
In the raw image, minor footprints of the os are present. 
The raw images are written  from scratch 


Service image 
Service images are the images that we pull from docker hub
Every service image has a raw image in it. 
Service image are also called as ready to us image. 

8. Command to find the root directory of docker 
Docker info | gret -i root



Return value 


9. Command to remove a image 
Docker rmi (image id or image name) 




			Containers 


Creating a docker in detach mode 

Docker container run -d  –name=test ngnix
The above command will create a container having name test in the nginx image and it will be in detach mode ( running in background). 



The results will be a container id 

Docker ps 
This command is used to check the number of containers running 
Ps means process 

Docker ps -a 
 Cmd used to list all containers which are stopped or running 

Docker stop test(name of the container ) 
Use to stop the container

Docker start test( name of the container)
Use to start the container. 


5. Docker top test(container name)
Use to check how many processes are running in a container


Docker exec -it test bash 
The above command is used to open a docker in interactive terminal mode (-it) in bash ( test is the name of the container) 
Bash is a command to be executed inside the container. 

Exit command is used to exit the docker container


Docker top test 

The command shows the processes of the docker container. 

Docker inspect test( name of the container) 
The above command is used to check the ip address, mac address, network settings and all other resources of the container. 

So by default the docker creates a bridge network when installed and running. 
So basically it creates a private internal network with the host machine. 
Allows containers connected to it to communicate with each other. 
Assigned each connected container a unique ip address  from the bridge network’s subnet. ( ranging from 172.10.0.0/16)
This means containers will receive ip address ranging from 172.17.0.1 - 172.17.255.255

Docker network ls 
The command is used to view the bridge and network id of the bridge 

Docker network inspect bridge | grep -i subnet
The above command is used to check the subnet from where ip address will assigned to the containers 
9
Ping 172.17.0.0
The ping command is used to check packets if are being received.

Docker stats 
The command is used to check the  usage consumed by the docker.
So it tells how much memory is consumed by each container. 

Docker system df 
The above command is used to find the disk space usage by the docker images, containers, volumes and cache. 

Touch file.txt command is used to create file inside the container 
Docker exec -it test filename.tx

 
Note : to run a raw image -it( interactive terminal)  must be used in the command and to run service image -d (detach) must be used in the command

-------------------------------------------------------------------------------------------------------------------------------------------------

                                                         container file system

* So docker images are created as a series of read only layers. these layers are stacked together using union filesystem (UNIONFS).
* so when a container is created, docker creates a new writable layer on top of the read only layer. All the changes made to the container are written in the writable layer. 
* So ovelay is a unionfilesystem. in genera overlay is a default storage driver in docker. 

overley > lower layer read only 
overlay2 > upper layer writable. 

