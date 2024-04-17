### Remove all running instances

`docker rm -f $(docker ps -a -q)`

### And similar for all images

`docker rmi $(docker images -q)`

### Want to move docker data to another drive on Windows?

[Move docker wsl drive to another drive on Windows](https://dev.to/kimcuonthenet/move-docker-desktop-data-distro-out-of-system-drive-4cg2)

## Export and Import Docker images across machines

Export to file: `docker save [image_name] > image.tar`

Import image from file: `docker load -i image.tar`

## Add container to a docker network

`docker network connect [networ_name] [container_name]`
