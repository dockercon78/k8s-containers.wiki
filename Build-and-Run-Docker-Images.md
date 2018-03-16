Step 1 
  Create a folder(directory) on your machine to save Docker file (Either by GUI or Terminal )

Ex: Say the folder name as "Docker"

Step 2
  Create a Docker file(flat file without no extension) in the folder created in the above step

Ex: name the docker file as "Dockerfile"

Step 3 
  Open the docker file created in the "Docker" folder.

  docker file should start with a keyword "From" followed by the OS(ubuntu,Nginx,Centos ..etc) and save the docker file

Ex: From Nginx

Step 4
   Navigate to the Docker folder created in your machine using the Terminal 

Ex: $ cd Desktop/Docker

Step 5
    Now create the Docker Image for the docker file by using the command Docker build

Ex : $ docker build -t <DockerImageName> . 

   Here in the <DockerImagename> you can give any name for your docker image

   Now the Docker Image is created.

   To view the docker image that is created use the following command

Ex: $ docker images

    By executing the above command we will get the following info as

    REPOSITORY           TAG                 IMAGE ID            CREATED             SIZE
    redis-server         latest              23bab59e97b1        23 hours ago        155MB

 Step 6

    Now create a Container in the Docker Image which we have created now. To create a container use the following command

Ex : $ docker run --name <DockerContainerName> -t <DockerImageName> 

Step 7 
   To view the docker container created use the command below command.

Ex : $docker ps

Step 8

   To run a new command in the running container see the following command

Ex : $docker exec -ti <DockerContainerName> sh
   
 
 
  
 



 


 
    