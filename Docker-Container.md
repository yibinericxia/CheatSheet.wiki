### Show all the options on docker container command
> docker container --help

### List the containers running [including stopped ones)
> docker container ls [-a]

### Show the live stream (or disable streaming) of all (or one) container resource
> docker stats [--no-stream] [containerName]

### Run a container (in background with port published) 
> docker [container] run [--detach/-d] [--publish/-p localPort:containerPort] --name containerName imageName:version

### Stop a running container
> docker [container] stop containerName

### Restart a stopped container
> docker [container] restart containerName

### Delete a stopped [or running] container
> docker [container] rm [-f] containerName

### Check container logs [the last number of lines]
> docker [container] logs containerName [--tail number]

### Access container via bash (or run command)
> docker exec -it containerName bash/command