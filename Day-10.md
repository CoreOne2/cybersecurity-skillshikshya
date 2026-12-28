# Day 10

```text
Docker 
tools that build image and run container ( environment shift issue fixed by docler by sharing full package that sets environment and run smoothly )

Container 
lightweight self contained package that bundles code , run time , libraries etc so software run predictably across environment

Example : shipping container / isolated , standarized and portable

• docker pull <image>: Downloads an image from Docker Hub to your machine.
• docker images: Lists all Docker images currently stored locally on your machine.
• docker run -d -p <host_port>:<container_port> <image>: Creates and starts a container in the background (-d) and maps a port on your machine to a port inside the container (-p).
• docker ps: Lists only currently running containers.
• docker stop <container>: Gracefully stops a running container.
• docker ps -a: Lists all containers on your machine (both running and stopped).
• docker rm <container>: Deletes a stopped container (use docker rm -f <container> to force-delete a running one).
• docker rmi <image>: Deletes a local image (the image cannot be in use by any container).

-- use sudo if not run the syntax --

Syntax : sudo docker run -d -p 8080:80 nginx
 -d : detached / run in background
 -p : port
 8080 : own assigned IP
 80 actual port used by nginx
```

## Screenshots

![Docker pull](Docker%20pull.png)

![check image in docker](check%20image%20in%20docker.png)

![run docker through port in browser](run%20docker%20through%20port%20in%20browser.png)

![check ping in docker browser](check%20ping%20in%20docker%20browser.png)

![nginx print through private IP](nginx%20print%20through%20private%20IP.png)

![stop docker](stop%20docker.png)
