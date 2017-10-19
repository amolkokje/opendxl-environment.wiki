Welcome to the opendxl-environment wiki!

**Instructions to create a new container:**

If you want to create a centos based docker container, remove the file Dockerfile after the checkout. If you want to create a debian, then remove the file Dockerfile_Centos. 

BUILD: docker build -t <image_name> <docker_file_location_folder>
     example: docker run build -t a4 C:\docker

RUN: docker run --entrypoint cloudcmd -p <localhost_port>:8000 -v <local_machine_folder>:/opendxl -t <image_name>
     example: docker run --entrypoint cloudcmd -p 8888:8000 -v /c/docker/opendxl:/opendxl -t a4

with this, you are also able write your code in the mounted local drive, and then run it in the docker container
you can also connect using url: http://localhost:<localhost_port>. For the above example, it would be: http://localhost:8888
