### Remove all running instances

`docker rm -f $(docker ps -a -q)`

### And similar for all images

`docker rmi $(docker images -q)`