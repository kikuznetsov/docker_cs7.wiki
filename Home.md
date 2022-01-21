Welcome to the docker_cs7 wiki!

Here is some helpful command:
1/ To build/update an image from the Dockerfile for further uploading it into the Google Cloud; 
We assume that Dockerfile is placed at PATH; Also we assume that we have a project on Google CLoud called PROJ_NAME

$ docker build -t gcr.io/<PROJ_NAME>/cs7.1 <PATH>

2/ To run a command for some container:

$ docker run -it gcr.io/<PROJ_NAME>/cs7.1 /bin/bash

3/ To upload a container to google cloud:
 
$ gcloud auth login

$ gcloud docker  -- push gcr.io/<PROJ_NAME>/cs7.1
The container should appear at the Tab "Container Registry" of Google Cloud

4/ To run the uploaded container you need to go to the Tab "Container Registry" of Google Cloud, 
 - find the uploaded image and click Deploy.
 - Click deploy to GKE (Google Kubernetis Engine)
 - configure VM instance: choose type of instance (E2, C2 etc) and provide a tag to the uploaded image 

5/ To use the uploaded container from the shell of Google Cloud: 
 - Open google shell
 - $ docker pull gcr.io/<PROJ_NAME>/cs7.1 
 - $ docker run -it gcr.io/<PROJ_NAME>/cs7.1 /bin/bash

 
4/ To build container from the Dockerfile automatically on Google Cloud: 

5/ To make 
