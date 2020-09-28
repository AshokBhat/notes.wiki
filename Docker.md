## About
* Most popular [[container]] software
* Service has both free and premium tiers
* Started in 2013 and is developed by [[Docker Inc]]
### How docker works
![How docker works](https://docs.docker.com/engine/images/architecture.svg)
### Terminologies
#### Docker Engine
* Software that hosts the containers
#### Container
* Runtime instance of a docker image
#### Dockerfile
* A text document that contains all the commands you would normally execute manually in order to build a Docker image. 
#### Docker image
* Basis of containers
* An ordered collection of root filesystem changes and the corresponding execution parameters for use within a container runtime. 
* Typically contains a union of layered filesystems stacked on top of each other. 
* Does not have state and it never changes.
#### Layer	
* A modification to the image represented by an instruction in the Dockerfile
#### Tag
* A label applied to a Docker image in a repository. 
#### Repository
* A set of Docker images
* The different images in the repository can be labeled using tags.
#### Docker Hub
* A centralized resource for working with Docker and its components

## See Also
* [[Kubernetes]]
