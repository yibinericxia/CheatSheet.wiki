### Build image from the Dockerfile and tag the image
> docker build -t image-name:version

### Retag the image
> docker tag image-name:version [repo-name/]new-image-name:version

### List all images stored locally
> docker image ls

### Show the image history
> docker image history image-name:version

### Inspect the image
> docker image inspect image-name:version

### Check image content by running an interactive shell container
> docker run -it image-name:version sh[|bash]

### Delete an image stored locally
> docker image rm image-name:version[|image-id]

### Pull an image from a registry
> docker pull repo-name/image-name:version

### Push an image to a registry
> docker push repo-name/image-name:version

### Save the image as a tar ball
> docker image save -output=filename.tar image-name:version


