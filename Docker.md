# Intro

```bash
docker   # List Docker CLI commands
docker container

docker -v   # Display Docker version and info
docker info

docker run hello-world   # Execute Docker image

docker image ls   # List Docker images

docker container ls   # List Docker containers (running, all, all in quiet mode)
docker container ls -a
docker container ls -aq
```

## Create image using this directory's Dockerfile
`docker build -t friendlyhello`

## Run "friendlyhello" mapping port 4000 to 80 (foreground, detached mode)                    
`docker run -p 4000:80 friendlyhello`               

`docker run -d -p 4000:80 friendlyhello`

## Gracefully stop the specified container
`docker container stop <hash>`

## Force shutdown of the specified container                      
`docker container kill <hash>`                       

## Remove containers from this machine (specific, all)
`docker container rm <hash>                        
`docker container rm $(docker container ls -a -q)`

## List all images on this machine
`docker image ls -a`    

## Remove images from this machine (specific, all)                            
`docker image rm <image id> `                       

`docker image rm $(docker image ls -a -q)`    

## Log in this CLI session using your Docker credentials     
`docker login`                                     

## Tag <image> for upload to registry
`docker tag <image> username/repository:tag`

# Upload tagged image to registry        
`docker push username/repository:tag`      

# Run image from a registry         
`docker run username/repository:tag`               
