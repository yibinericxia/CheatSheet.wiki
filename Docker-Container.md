### Show all the options on docker container command
> docker container --help

### List the containers running [including stopped ones)
> docker container ls [-a]

### Run a container
> docker [container] run --name containerName imageName:version

### Stop a running container
> docker [container] stop containerName

### Restart a stopped container
> docker [container] restart containerName

### Delete a stopped [or running] container
> docker [container] rm [-f] containerName

### Check container logs [the last number of lines]
> docker [container] logs containerName [--tail number]