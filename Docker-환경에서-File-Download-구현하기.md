### Docker selenium 설치하기
- **https://hub.docker.com/r/selenium/standalone-chrome/ 에 접속**
- docker pull command 확인 후 실행하기
```shell
$ docker pull selenium/standalone-chrome
```

### Docker 실행하기
```shell
$ docker run -d -p 4444:4444 selenium/standalone-chrome:3.4.0-einsteinium
$ docker ps
$ docker attach 'container id'
```