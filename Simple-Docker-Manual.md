## Docker 등장 배경
- [Docker 기본부터 배포까지](https://blog.appleseed.dev/post/docker-from-basics-to-production/)

## Docker, Docker Compose 설치 방법 (ubuntu 환경)

### Docker
1. Docker 구 버전 제거
 	```console
	$ sudo apt-get remove docker docker-engine docker.io containerd runc
 	```
2. https 관련 패키지 설치
   ```console
   $ sudo apt-get update
   $ sudo apt-get install \
   apt-transport-https \
   ca-certificates \
   curl \
   gnupg \
   lsb-release
   ```
3. Docker 공식 GPG key 추가
   ```console
   $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
   ```
4. Docker "stable" repository 셋업
   ```console
   $ echo \
   "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
   (lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   ```
5. Docker 설치
   ```console
   $ sudo apt-get update
   $ sudo apt-get install docker-ce docker-ce-cli containerd.io
   ```
6. 현재 사용자에게 docker 실행 권한 부여
   ```console
   $ sudo groupadd docker
   $ sudo usermod -aG docker $USER
   ```
7. 실행 확인
   ```console
   $ docker -v
   ```

### Docker Compose
1. docker-compose "stable" 버전 설치
   ```console
   $ sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
   ```
2. docker-compose에 실행 권한 부여
   ```console
   $ sudo chmod +x /usr/local/bin/docker-compose
   ```
3. 실행 확인
   ```console
   $ docker-compose -v
   ```

## 대략적인 Docker 배포 순서
1. 각 프로젝트 폴더 최상단에 Dockerfile 작성
2. 프로젝트들의 부모 폴더 혹은 적절한 곳에 docker-compose.yml 작성
3. docker-compose build (이미지 빌드)
4. docker-compose up -d (컨테이너 생성 후 백그라운드로 실행)

## Dockerfile 예시 (ils-portal)
```dockerfile
FROM node:14-alpine # base 이미지

WORKDIR "/app" # 작업 디렉토리를 /app으로 지정. 이후 명령어들은 해당 디렉토리를 기준으로 동작

COPY package*.json ./ # 이미지 내 /app 폴더로 package.json, package-lock.json 복사

RUN apk add --no-cache make gcc g++ python # node-gyp

ENV LANG=ko_KR.UTF-8 \ # 추가 환경 설정
	LANGUAGE=ko_KR.UTF-8

RUN npm i # 의존 패키지 설치

COPY . . # 프로젝트 파일 복사

CMD ["npm", "start"] # npm start

```

## docker-compose.yml 예시 (ils-portal)
```yaml
version: '3'

services:
    front: # 서비스명
        build: # 빌드 옵션
            context: .
            dockerfile: Dockerfile
        container_name: "portal" # 컨테이너명
        
        # 재시작 정책
        # * unless-stopped
        # - 컨테이너가 명시적으로 중지되거나 Docker가 다시 시작되는 경우를 제외하고 항상 재시작
        restart: unless-stopped 
        ports: # 포트 정보
            - "3001:3001"
        volumes: # 컨테이너 내 데이터 보존
            - /app/node_modules
            - /docker/is/portal:/app
        environment: # 환경변수 지정
            - TZ=Asia/Seoul
            - LC_ALL=C.UTF-8
```

## 주요 명령어 목록
### docker
 - docker ps : 현재 실행중인 docker 컨테이너 목록
 - docker stop [CONTAINER_NAME] : 컨테이너 정지(삭제는 아님)
 - docker restart [CONTAINER_NAME] : 컨테이너 다시 시작
 - docker logs [CONTAINER_NAME] : 동작 목록 확인
 - docker build : Dockerfile을 바탕으로 이미지 빌드
 - docker rm [CONTAINER_NAME] : 컨테이너 삭제
 - docker rmi [IMAGE_NAME] : 이미지 삭제
 - docker exec -it [CONTAINER_NAME] /bin/sh : 실행 중인 컨테이너에 접속
 - docker rmi $(docker images -f "dangling=true" -q) : \<none\> 이미지(더미 이미지) 일괄 삭제
 - docker rm $(docker ps -a -q) : 종료된 도커 컨테이너 일괄 삭제
    
### docker-compose
  - docker-compose up -d : docker-compose.yml 파일 내용 대로 docker 컨테이너 생성 후 실행 (-d: background 옵션)
  - docker-compose down : 실행 중인 서비스들 일괄 정지 후 컨테이너 삭제
  - 나머지 명령어들은 docker-compose [COMMAND] [SERVICE_NAME]으로 입력하면 docker 명령어와 동일하게 사용 가능