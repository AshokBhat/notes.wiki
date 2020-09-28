## About
* Most popular [[container]] software
* Service has both free and premium tiers
* Started in 2013 and is developed by [[Docker Inc]]
### Docker Engine
* Software that hosts the containers
### How docker works
![How docker works](https://docs.docker.com/engine/images/architecture.svg)
### Terminologies
#### Container
* Runtime instance of a docker image.
* Consists of (1) A Docker image (2) An execution environment (3) A standard set of instructions
#### Dockerfile
* A text document that contains all the commands you would normally execute manually in order to build a Docker image. 
* Docker can build images automatically by reading the instructions from a Dockerfile.
#### Docker image
* Docker images are the basis of containers. 
* An Image is an ordered collection of root filesystem changes and the corresponding execution parameters for use within a container runtime. 
* An image typically contains a union of layered filesystems stacked on top of each other. 
* An image does not have state and it never changes.
#### Layer	
* In an image, a layer is a modification to the image, represented by an instruction in the Dockerfile. 
* Layers are applied in sequence to the base image to create the final image. 
* When an image is updated or rebuilt, only layers that change needs to be updated, and unchanged layers are cached locally. 
* This is part of why Docker images are so fast and lightweight. 
* The sizes of each layer add up to equal the size of the final image.
#### Tag
* A tag is a label applied to a Docker image in a repository. 
* Tags are how various images in a repository are distinguished from each other.
#### Repository
* A repository is a set of Docker images. 
* A repository can be shared by pushing it to a registry server. 
* The different images in the repository can be labeled using tags.
#### Docker Hub
The Docker Hub is a centralized resource for working with Docker and its components. 
It provides the following services:
* Docker image hosting
* User authentication
* Automated image builds and work-flow tools such as build triggers and web hooks
* Integration with GitHub and Bitbucket

## See Also
* [[Kubernetes]]
