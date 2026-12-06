# Build the docker image
docker build -t ghcr.io/variton/iperfalgo:1.0 .

# Instance the container
docker run --name=perfalgo --hostname=morpheus -v $PWD:/home/perfalgo --net=host --restart=no -it ghcr.io/variton/iperfalgo:1.0 /bin/bash
