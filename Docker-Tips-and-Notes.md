### Remove all running instances

`docker rm -f $(docker ps -a -q)`

### And similar for all images

`docker rmi $(docker images -q)`

### Want to move docker data to another drive on Windows?

[Move docker wsl drive to another drive on Windows](https://dev.to/kimcuonthenet/move-docker-desktop-data-distro-out-of-system-drive-4cg2)