#### search a docker image
```
docker search debian
```

#### get a docker image
```
docker pull ubuntu
docker pull "armhf/debian"
```

#### list all docker images (locally)
```
docker images
```

#### delete a docker image (locally)
```
docker rmi ubuntu
docker rmi {container id}
```

#### delete all docker images (locally)
```
docker rmi $(docker images -q)
```

#### delete all docker running containers
```
docker rm $(docker ps -a -q)
```

#### check which container running
```
docker ps
docker ps -a #all containers
```

#### run a docker image and execute an action
```
docker run {image_name} /bin/echo Hello World
```

#### run a docker image and get a cmd line access
```
docker run -d -t -i {image_name} /bin/bash
```

#### attach an instance
```
docker ps # find the container id
docker attach {container id}
```

#### detach an instance (still up)
```
CTRL+P and CTRL+Q
```

#### create a docker image
```
docker commit {container id} {new_image_name}
```

#### stop a container
```
docker stop {container id}
```

#### expose port 4000 (locally) to 80 (docker image)
```
docker run -d -t -p 4000:80 -i {image_name} /bin/bash
```

#### share a local directory
```
mkdir /home/remy/test
docker run -d -p 4000:80 -v /home/remy/test:/test -it {image_name}
```

#### df for docker
```
docker system df
```
