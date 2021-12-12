### Show all the options on docker container command
> docker container --help

### List the containers running [including stopped ones)
> docker container ls [-a]

### Run a container
> docker [container] run --name container-name image-name:version

### Stop a running container
> docker [container] stop container-name

### Restart a stopped container
> docker [container] restart container-name

### Delete a stopped [or running] container
> docker [container] rm [-f] container-name

### Check container logs [the last number of lines]
> docker [container] logs container-name [--tail number]