# Comandos Docker

cd Stacks/app
docker build -t frontend .
docker images
cd ..
docker swarm init
docker stack deploy -c compose.yaml my-stack
docker stack ls
docker stack rm my-stack
docker swarm leave --force
