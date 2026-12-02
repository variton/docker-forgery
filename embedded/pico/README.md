# Build the docker image
docker build -t icxx-pico:1.0 .

# Instance the container (has been prepared)
docker run --name=cxx-pico --hostname=cypher -v $PWD:/home/cxx-pico ---device=/dev/ttyUSB0:/dev/ttyUSB0 -net=host --restart=no -it icxx-pico:1.0 /bin/bash
