The pipeline implements CI/CD by running every 24 and every time a new commit is pushed to the Github repository using a webhook.

***

### The Jenkins pipeline contains 3 stages:

## Checkout
Takes the latest version of the code in Fireant's Github repository on the main branch.

## Build
Locates the Dockerfile on the main branch and uses it to build a Docker image.

## Upload
Upload the new Docker image to [Fireant's Dockerhub repository](https://hub.docker.com/repository/docker/fireantci/fireant).