How to start: <br>
docker build -t lamp . <br> 
docker run -t --cap-add SYS_PTRACE -p 8080:8080 -p 6060:80  lamp