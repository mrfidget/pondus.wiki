## Steps to deploy

* ### Set up ELK, use the elasticsearch.yml file in the ELK_SETUPS folder issue #4 provides details on how to.
* ### run the container, if you want to do it by hand and not Portainer try this: 

`docker -d -p [YOUR HOST PORT]:80  -e "ELK_URL=[YOUR ELK URL AND PORT NUMBER]" mrfidget/pondus:latest`

This will download the latest image, build the container so that you can access it via [YOUR HOST PORT] on your docker instance container and it will send data to [YOUR ELK URL AND PORT NUMBER]