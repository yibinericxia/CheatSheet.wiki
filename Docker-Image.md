### Build image from the Dockerfile and tag the image
> docker build -t imageName:version

### Retag the image
> docker tag imageName:version [repoName/]newImageName:version

### List all images stored locally
> docker image ls

### Show the image history
> docker image history imageName:version

### Inspect the image
> docker image inspect imageName:version

### Check image content by running an interactive shell container
> docker run -it imageName:version sh[|bash]

### Delete an image stored locally
> docker image rm imageName:version[|imageId]

### Pull an image from a registry
> docker pull repoName/imageName:version

### Push an image to a registry
> docker push repoName/imageName:version

### Save the image as a tar ball
> docker image save -output=filename.tar imageName:version


