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
[issue-tracker/action.yml at BE-deploy · honeySleepr/issue-tracker · GitHub](https://github.com/honeySleepr/issue-tracker/blob/BE-deploy/.github/workflows/action.yml)
script가 길어서 따로 파일로 빼내는 방법이 나을 수 있을 것 같다.


### Rolling? Blue-Green?

> 위 배포 구조를 보면 결국 요청을 처리하는 WAS는 언제나 1개이다. 동시에 2개로 라우팅을 하지 않는다(아직 어떻게 하는줄 몰라서 그런거지만 여튼)
> 그러면 내가 하고 있는건 Rolling 배포가 아니라 Container 1개짜리 **Blue-Green 배포**에 더 가까운 건가..? 

![BBB137A2-47D3-4425-B25D-1CAC0003B8AE](https://user-images.githubusercontent.com/92678400/177240632-8ef7fb40-cc31-4c5a-aa97-ca07dd65d54e.png)
![160E7587-708B-461F-96D6-B38B0C0CD360](https://user-images.githubusercontent.com/92678400/177240636-a32a1b1a-157d-4618-b0cd-d3d35e2ab193.png)

출처 : [Infrastructure 무중단 배포의 2가지 방법 (Rolling Update, Blue-Green Update)](https://wonit.tistory.com/330)
</details>