How to start: <br>
## Init postgres (db.out.zip is not here)
cd postgres<br>
docker build -t postgres-mapas . <br>
docker run --name postgres-mapas -d  postgres-mapas <br>

## Init tomcat 
cd ../tomcat/ <br>
docker build -t tomcat-mapas . <br>
docker run  -t --link postgres-mapas:postgres  --name tomcat-mapas -v /srv/www/mapas --cap-add SYS_PTRACE  -d tomcat-mapas <br>


## Init apache 
cd ../apache/ <br>
docker build -t apache-mapas . <br>
docker run --link tomcat-mapas:tomcat --link postgres-mapas:postgres --volumes-from tomcat-mapas  -p 6060:80 -d  apache-mapas
