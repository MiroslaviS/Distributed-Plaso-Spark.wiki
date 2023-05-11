# Plasospark installation guide

The Plasospark is using:
* Extractors from [Plaso](https://github.com/log2timeline/plaso) Log2Timeline tool
* Docker infrastracture based on [Tarzan docker infrastructure project](https://gitlab.com/rychly-edu/projects/tarzan-docker-infrastructure)

Plaso extractors were adopted to an Apache Spark infrastructure. The extraction tool is controlled by a Webservice via Rest API. The project is using HDFS infrastructure as distrbuted storage for files used in extraction.

The following guide explains how to install/build the project and deploy the project infrastructure with Docker images.

# Building
**Docker engine** needs to be installed on the machine to be able to build project images. 

There project infrastructure consist of 3 different docker images:
1. Spark image for spark infrastructure (Spark version 2.4.4 compatible with Hadoop 3.2)
2. Webservice image
3. HDFS image for distributed storage (Hadoop HDFS version 3.2.2)

Only the first two images needs to be build. The HDFS image is downloaded from image [repository](https://gitlab.com/rychly-edu/docker/docker-hdfs). 

## Building Spark image
Dockerfile for Spark image is located in project structure `/spark/Dockerfile`. The build needs to be initiated from root directory of project because of `COPY` command used for Plasospark components: **spark**, **dfvfshadoop** and **Plaso project**. 

```
cd Distributed-Plaso-Spark
docker build -f spark/Dockerfile .
```

## Building Webservice image
Dockerfile for Webservice image is located in project structure `Distributed-Plaso-Spark/docker-app/Dockerfile`. The build needs to be initiated from root directory of project because of `COPY` command used for Plasospark components: **Plaso project**

```
cd Distributed-Plaso-Spark
docker build -f docker-app/Dockerfile .
```


## Deployment
```
cd Distributed-Plaso-Spark/services
docker-compose up
```

The default infrastructure is defined in Docker compose file located in `Distributed-Plaso-Spark/services/docker-compose`. The compose file will download a pre-built images from Plasospark repository and HDFS image will be download from Tarzan repository. 

Plasospark source codes are mounted as volume into Plasospark running container in `/app`. In case of modification of the Plasospark source code the webservice is restarted and the modifications are load (The Flask framework is run in debug version as default).

In case of modification of the images rebuild the images and all necessary script/dependencies are loaded with script inside `entrypoint.sh` script.

