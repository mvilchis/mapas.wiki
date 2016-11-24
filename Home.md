How to start: <br>

## Init tomcat 
cd ../tomcat/ <br>
docker build -t tomcat-mapas <br>
docker run  -t  --name tomcat-mapas -v /srv/www/mapas --cap-add SYS_PTRACE  -d tomcat-mapas <br>


## Init apache 
cd ../apache/ <br>
docker build -t apache-mapas <br>
docker run --link tomcat-mapas:tomcat --volumes-from tomcat-mapas  -p 6060:80 -d  apache-mapas
