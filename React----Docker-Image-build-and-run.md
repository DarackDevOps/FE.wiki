React -> Docker Image build and run 

ref [참조]
(https://chaewonkong.github.io/posts/dockerizing-react-app.html)

(https://velog.io/@pop8682/Docker-Cannot-connect-to-the-Docker-daemon-at-unixvarrundocker.sock.-Is-the-docker-daemon-running-%EC%97%90%EB%9F%AC-%ED%95%B4%EA%B2%B0)

(https://subicura.com/2017/02/10/docker-guide-for-beginners-create-image-and-deploy.html)

리눅스에 도커 설치 방법 >
curl -fsSL https://get.docker.com/ | sudo sh

설치 확인>
docker version

build 명령어 >
docker build -t react-dockerize:dev .

run 명령어>
sudo docker run -i -t -v ${PWD}:/app -v /app/node_modules -p 1401:1400 --rm react-dockerize:devㅂ

sudo docker run -itd ${PWD}:/app -v /app/node_modules -p 1401:1400 --rm react-dockerize:dev

5432 포트가 사용 중인지 여부 확인하기 > sudo lsof -i :5432

실행 중 Container image 보기 > docker ps -a 

docker ps -a 후 예시>
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES

실행 중인 docker stop(정지) > sudo docker stop {container id)