### To stop a Container
cd into /opt/(e.g perry)
sudo docker-compose stop


stop all containers:
docker kill $(docker ps -q)

remove all containers
docker rm $(docker ps -a -q)

remove all docker images
docker rmi $(docker images -q)