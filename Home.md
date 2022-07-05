# TIL
> 그날 배운 것은 메모 형태로 간단히 적고,<br> 추후 학습 정리는 wiki page에 추가하거나 블로그와 병행한다
<br>
<details><summary>7월 4일</summary>

## `tee` 명령어
* `echo "AAAAAA" > /etc/nginx/conf.d/service-url.inc`

> service-url.inc 파일의 내용을 “AAAAA” 로 덮어씌우려 했으나 Permission Denied 되었다

1. `sudo echo "AAAAAA" > /etc/nginx/conf.d/service-url.inc`, <br>
`echo "AAAAAA" > sudo /etc/nginx/conf.d/service-url.inc` 등은 당연히 동작하지 않았다.

2. 출력 내용을 파일에 넣는 tee 명령을 이용하여 해결하였다
`echo "AAAAAA" | sudo tee /etc/nginx/conf.d/service-url.inc`


## Forward Proxy, Reverse Proxy

> 사용자로부터 오는 요청을 처리해주는게 Forward Proxy,
> 그 요청들을 각 server로 뿌려주는게 Reverse Proxy 인 듯 하다.

![54BBDFFC-4121-454E-8BBD-B3FE905FDA65](https://user-images.githubusercontent.com/92678400/177240599-bcb35f91-e273-4e1b-a2e7-08a6c93829ee.png)
![494D635A-31EC-44C7-9FE6-70164DF9E9AB](https://user-images.githubusercontent.com/92678400/177240605-bc4a2397-588a-4c3a-b1a8-f4547d77cfc4.png)

출처: [NGINX에 대한 정리 #Upstream #Reverse Proxy #Proxy_pass](https://developer88.tistory.com/299)

## Nginx 무중단 배포

> Docker + GitHub Action + Nginx
> 한 인스턴스를 사용하여  **Rolling 배포** 형식으로 구현하였다
 
1. Nginx가 컨테이너A 로 요청을 라우팅 한다.
2. 새 버전이 나오면 새 컨테이너B를 띄워 새 버전을 배포한다. Spring boot 서버의 실행이 완료되면, Nginx 라우팅을 컨테이너B로 전환한다.
3. 구 버전이 돌아가던 컨테이너A는 중지시킨다.

![AA564AA0-5FED-4313-AB46-7FC1B4901C5C](https://user-images.githubusercontent.com/92678400/177240643-644f81b9-520b-4c68-8aab-2245676a8478.png)

### GitHub Action
https://github.com/honeySleepr/issue-tracker/blob/BE-deploy/.github/workflows/action.yml<br>
<details><summary>action.yml</summary>

```
name: GitHub workflow - Java with Gradle

on:
  push:
    branches: [ "BE-deploy" ]

permissions:
  contents: read

jobs:
  job1:
    name: 1. Build jar
    runs-on: ubuntu-latest
    # 기본 경로 지정 https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_iddefaultsrun
    defaults:
      run:
        working-directory: ./backend

    steps:
      #     현재 커밋의 소스파일을 깃헙 서버로 가져온다
      - name: Checkout to current branch
        uses: actions/checkout@v3
      #     깃헙 서버에 JDK11 설치
      - name: Install JDK11
        uses: actions/setup-java@v3
        with:
          java-version: '11'
          distribution: 'temurin'

      - name: Swap environment variables
        working-directory: ./backend/src/main/resources
        run: |
          echo "${{ secrets.APPLICATION_YML }}" > ./application-prod.yml
          echo "${{ secrets.AUTH_YML }}" > ./auth-prod.yml
          echo "${{ secrets.AWS_YML }}" > ./aws.yml

      #     깃헙에서 테스트가 돌아가게 하려면 어떻게 해야하지? 일단은 안돼서 build 대신 bootJar로 변경
      - name: Build with Gradle
        run: ./gradlew bootJar

      - uses: actions/upload-artifact@v3
        with:
          name: jar_file
          path: ./backend/build/libs


  job2:
    needs: job1
    name: 2. Build & Push Docker Image
    runs-on: ubuntu-latest

    #     https://github.com/marketplace/actions/build-and-push-docker-images
    steps:
      - name: Checkout to current branch
        uses: actions/checkout@v3

      - name: Get artifact
        uses: actions/download-artifact@v3
        with:
          name: jar_file
          path: ./backend/build/libs

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2

      - name: Login to DockerHub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_PASSWORD }}

      - name: Build and push
        uses: docker/build-push-action@v3
        with:
          push: true
          tags: gruzzimo/issue_tracker:latest
          context: ./backend


  job3:
    needs: job2
    name: 3. Deploy to AWS EC2
    runs-on: ubuntu-latest
    # 무중단 배포 적용
    steps:
      - name: executing remote ssh commands using ssh key
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.PUBLIC_EC2_IP }}
          username: ubuntu
          key: ${{ secrets.PUBLIC_EC2_SSH_KEY }}
          script: |
            CURRENT_PORT=$(curl -s http://localhost/port)
            echo "@@@@@@@@@@@@@@@@@@@@@"
            echo "CURRENT_PORT : $CURRENT_PORT"
            echo "@@@@@@@@@@@@@@@@@@@@@"
            
            if [[ $CURRENT_PORT == 8080 ]]
            then
            IDLE_PORT=8081
            elif [[ $CURRENT_PORT == 8081 ]]
            then
            IDLE_PORT=8080
            else
            echo "> 일치하는 Port가 없습니다"
            echo "> 기본포트 8080을 할당합니다."
            IDLE_PORT=8080
            fi
            echo "@@@@@@@@@@@@@@@@@@@@"
            echo "IDLE_PORT = $IDLE_PORT"
            echo "@@@@@@@@@@@@@@@@@@@@"
            
            RUNNING_CONTAINER=$(sudo docker ps -a -q)
            sudo docker pull ${{ secrets.DOCKERHUB_USERNAME }}/issue_tracker:latest
            CONTAINER_ID=$(sudo docker run -d -p "$IDLE_PORT":"$IDLE_PORT" -e PORT="$IDLE_PORT" -e PROFILE=prod ${{ secrets.DOCKERHUB_USERNAME }}/issue_tracker:latest)
            
            TIMER=10
            while [[ $(sudo docker logs $CONTAINER_ID | grep "Started IssueTrackerApplication") == "" && TIMER -gt 0 ]];
            do
              sleep 5
              echo "Waiting for Spring Boot.."
              let "TIMER--"
            done
            
            echo "set \$service_url http://127.0.0.1:$IDLE_PORT;" | sudo tee /etc/nginx/conf.d/service-url.inc
            sudo systemctl reload nginx
            
            sudo docker stop $RUNNING_CONTAINER || true
            sudo docker system prune -f
```
</details>

script 파일로 뽑아내는 방법이 나으려나?


### Rolling? Blue-Green?

> 위 배포 구조를 보면 결국 요청을 처리하는 WAS는 언제나 1개이다. 동시에 2개로 라우팅을 하지 않는다(아직 어떻게 하는줄 몰라서 그런거지만 여튼)
> 그러면 내가 하고 있는건 Rolling 배포가 아니라 Container 1개짜리 **Blue-Green 배포**에 더 가까운 건가..? 

![BBB137A2-47D3-4425-B25D-1CAC0003B8AE](https://user-images.githubusercontent.com/92678400/177240632-8ef7fb40-cc31-4c5a-aa97-ca07dd65d54e.png)
![160E7587-708B-461F-96D6-B38B0C0CD360](https://user-images.githubusercontent.com/92678400/177240636-a32a1b1a-157d-4618-b0cd-d3d35e2ab193.png)

출처 : [Infrastructure 무중단 배포의 2가지 방법 (Rolling Update, Blue-Green Update)](https://wonit.tistory.com/330)
</details>