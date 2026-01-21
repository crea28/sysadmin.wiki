# Memento Docker


|Command|Description|
|--|--|
|docker search __image__|search a docker image called __image__|
|docker pull __image__|get a docker image called __image__|
|docker images|list all docker images (locally)|
|docker rmi __ubuntu__|delete a local docker image __ubuntu__
|docker rmi __container id__|delete a local docker image with __container_id__|
|docker rmi $(docker images -aq)|delete all local docker images|
|docker rm $(docker ps -a -q)|delete all docker running containers|
|docker ps|list all running containers|
|docker ps -a|list all containers|
|docker attach __container_id__|attach a container|
|CTRL+P and CTRL+Q|detach from a container|
|docker system prune (-a)|clean docker images|

#### Installation

```
sudo apt update
sudo apt install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian bookworm stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable docker
sudo systemctl start docker
```

#### run a docker image and execute an action
```
docker run {image_name} /bin/echo Hello World
```

#### run a docker image and get a cmd line access
```
docker run -d -t -i {image_name} /bin/bash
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

## Custom DNS
If you want to add custom dns servers : 
- Main docker configuration, add this to __/etc/docker/daemon.json__
```
"dns-opts": ["ip"]
```
- Into a docker-compose file :
```
dns: 
    - 192.168.1.1
```
