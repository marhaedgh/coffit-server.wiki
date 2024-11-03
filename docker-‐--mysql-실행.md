도커 이미지 빌드
```bash
sudo docker image build -t malhaedgh_db_image .
```

<br/>

도커 실행
```bash
sudo docker container run --name malhaedgh_db -d -p 3305:3306 --rm -v /home/guest/marhaedgh/docker/mysql_db:/var/lib/mysql malhaedgh_db_image
```

<br/>

도커 컨테이너 접속
```bash
sudo docker exec -it malhaedgh_db bash
```

<br/>

도커 컨테이너 강종
```bash
sudo docker stop malhaedgh_db
```

<br/>

도커 컨테이너 삭제
```bash
sudo docker rm malhaedgh_db
```