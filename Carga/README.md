# Comandos Docker

mkdir Carga
cd Carga
mkdir sitio1 sitio2 sitio3
vim sitio1/Dockerfile
cp sitio1/Dockerfile sitio2
cp sitio1/Dockerfile sitio3
vim sitio2/Dockerfile
vim sitio3/Dockerfile
mkdir proxy
vim proxy/Dockerfile
vim proxy/nginx.conf
docker network create red_balance
docker build -t sitio1 sitio1/
docker build -t sitio2 sitio2/
docker build -t sitio3 sitio3/
docker run -d --name backend1 --network red_balance sitio1
docker run -d --name backend2 --network red_balance sitio2
docker run -d --name backend3 --network red_balance sitio3
docker build -t proxy proxy/
docker run -d --name load-balancer -p 8080:80 --network red_balance proxy

