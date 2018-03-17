# Note: Docker software should be up and running on your machine.[Docker installation](https://www.docker.com/community-edition#/download)

Step 1: Create a folder(directory) on your machine to create and save Docker file (Either by GUI or Terminal )
        mkdir Redis
        ls
Step 2: Create a Docker file(flat file without no extension) in the folder created in the above step.
        https://github.com/dockercon78/k8s-containers/blob/master/Dockerfile
        Filename should be "Dockerfile"
  
Step 3: Now create the Docker Image for the docker file by using the command Docker build
        docker build -t <DockerImageName> . 
        To view the docker image that is created use the following command
        docker images
        By executing the above command you should similar output as below:
          REPOSITORY           TAG                 IMAGE ID            CREATED             SIZE
Step 4: Now create a Container by running the built image in step 4.
        To create a container use the following command
        docker run --name <DockerContainerName> -t <DockerImageName> 

Step 5: To view the docker container created use the command below command.
        docker ps

Step 6: To acess the running container execute the following command
        docker exec -ti <DockerContainerName> sh
        or
        docker exec -ti <DockerContainerName> sh 
        In the container, issue redis-cli command
        root@222aec767ca7:/# redis-cli
        127.0.0.1:6379> keys *
        (empty list or set)

   
 
 
  
 



 


 
    