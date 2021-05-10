# Docker Cheatsheet
Setting up a shared directory and display through the host

## Creation
To newly create and build this docker image:

Create a directory <container_name>:
```
   $ mkdir <container_name>
```
Copy this Dockerfile into that directory:
```
   cp Dockerfile <container_name>/.
```
Move to that directory:
```
   $ cd <container_name>
```
To build the docker file (might have to run with sudo 
```
   $ sudo docker build -t <docker_image_name> .
```

## Running
To run the image, or run it again retaining its state 
   but also exporting display from the container and
   sharing a directory between host and container:

Allow other processes to share the display:
```
   $ xhost +    #Allows or other processes to capture (show) the display
```
Now run the docker (Usually $DISPLAY is :0) and allow use of the camera -- you may need sudo privilege
```
   $ sudo docker run  -it  -e DISPLAY=$DISPLAY  -v /tmp/.X11-unix:/tmp/.X11-unix \
                      --device /dev/video0 \
                      -v /<path_to_a host_directory>/<directory_on_host>/:/<directory_path/name>/  <docker_image_name>
```


Handy docker commands:
List all the docker images
```
   $ sudo docker ps -a 
```
If the docker image is stopped (otherwise can skip the first command below if not stopped)
```
   $ sudo docker start <container ID from ps -a above>
   $ sudo docker attach <container ID from ps -a above>
```
