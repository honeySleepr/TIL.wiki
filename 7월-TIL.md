
<details><summary>7월 4일(월) - GitHub Actions</summary>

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


<details><summary>7월 5일(화)</summary>

## apt VS apt-get

`apt-get`의 조금더 유저 친화적인 버전이 `apt` 이다
	* 작동과 명령어들은 거의 같다.(install, remove, upgrade 등)
	* 불필요한 정보들은 숨기고, 시각적인 효과(progress bar등)를 제공한다
	* apt 에만 있고 apt-get에는 없는 명령어들이 있다(search 등)

일반적으로는 `apt`를 사용하고, 
script를 짤 때는 하위 호환성을 위해 `apt-get`을 쓰는걸 추천한다

### update, upgrade
`apt update` 는 신규 package 버전이 있으면 fetch 해온다
`apt upgrade` 는 fetch 해온 버전을 설치한다.

update & upgrade 를 통해 다운 받을 수 있는 package 리스트를 새로고침 해줘야 `apt install` 할 때 최신 버전을 받을 수 있다.

## 알고리즘 문제풀이
투 포인터를 활용하는 문제들을 풀었다.

## 스프링 부트란?
스프링 프레임워크와 다음 기능들을 함께 제공한다	

* Tomcat 웹서버를 내장하고 있다.
* 빌드에 필요한 라이브러리들을 알아서 구성해준다.
* 현재 스프링 프레임워크 버전과 호환되는 최신 버전의 외부 라이브러리를 자동으로 구성해준다
* 각종 설정들이 기본값으로 설정되어있다

## 다형성
* 인터페이스를 구현한 객체 인스턴스를 실행 시점에 유연하게 변경할 수 있다.
* 클라이언트를 변경하지 않고, 서버의 구현 기능을 유연하게 변경할 수 있다.

> 내 말로 설명을 못하겠다. 그만큼 이해가 아직 부족한 것 같다.

</details>

<details><summary>7월 6일(수) - Spring 핵심원리 기본편 시작</summary>

#### 오늘 한 일
- 알고리즘 풀기
- 스프링 핵심원리 기본편 강의 듣기

## 모든 폴더 중 한 폴더만 .gitignore 제외하기 
* 상황

![64EFCB2A-A965-491A-9581-13C5170AF3D4](https://user-images.githubusercontent.com/92678400/177596876-0b8f4336-94c5-4d7d-a659-a32d37408191.png)


1. Inflearn 폴더에 `.git` 파일이 있고, Inflearn 하위 폴더가 여러개 있다

2. `git status` 했을 때 Spring-core-basic 폴더 내의 파일들만 보고 싶다

* 해결
.gitignore
```
*
!Spring-core-basic/
!Spring-core-basic/**
```
	* `*` : 모든 파일 폴더, 하위 폴더 ignore
	* `!Spring-core-basic/` : 해당 폴더와 root의 파일들은 ignore 하지 않음
	* `!Spring-core-basic/**` : 해당 폴더의 하위 폴더들도 ignore 하지 않음

## SOLID
### SRP
단일 책임 원칙
> 한 클래스는 하나의 책임만 가져야 한다.

* 클라이언트 객체는 실행만 담당하고 구현 객체를 생성하고 연결하는 책임은 AppConfig가 담당

> **조용호**님 강의에서: 
> 여러 사람이 한 클래스에 대해 커밋을 하고 있으면 SRT 위반!
> ->  한 클래스에 대해서는 한 사람만 커밋 하도록 클래스들을 나누어야한다
> 클래스가 변경될 이유가 하나밖에 없다 = 응집도가 높다 = SRT 원칙을 따른다

### OCP (특히 중요)
개방 폐쇄 원칙
> 기능 확장에는 열려있되, 기존 코드의 변경에는 닫혀 있어야 한다. 

* ::기존 코드를 수정하지 않고, 새로운 코드만 추가해서 기능 확장을 할 수 있어야 한다!::
* AppConfig를 통해 **사용 영역**과 **구성 영역**으로 나누고, 클라이언트 코드가 추상화에 의존함으로써
* 다른 구체 클래스로 확장을 하더라도 클라이언트 코드의 변경은 하지 않는 상태를 만듬
——>**OCP 준수!**

### LSP 
리스코프 치환 원칙
> 하위 클래스는 인터페이스의 규약을 다 지켜야한다. 

* 인터페이스를 구현한 구현체를 믿고 사용하기 위해 필요한 원칙.
* ex) accelerate 메서드는 앞으로 전진하는 기능으로 정해졌는데 뒤로 가게 구현하면 LSP 위반

### ISP
인터페이스 분리 원칙
> 인터페이스도 단일 책임을 가지도록 분리해야한다.

* SRP의 인터페이스 버전이라고 할 수 있다.

### DIP (특히 중요)
의존관계 역전 원칙
> 구체화에 의존하면 안되고 추상화에 의존해야한다.

* 클라이언트는 인터페이스에만 의존해야한다. 구현 객체에는 의존하면 안된다.
* AppConfig를 쓰기 전까지는 Service 클래스에서 
 `Repository repository = new MemoryRepository()`
 형태로 선언되어 추상화(Repsitory)와 구체화(MemoryRepository)에 동시에 의존하는 형태였다.
-> DIP 위반!
 
* AppConfig을 사용함으로써 Service는 추상화인 Repository만 알고 있게 되었다. 
-> DIP 준수!

---
## 관심사의 분리
AppConfig가 생성자를 통해 의존관계를 주입해줌으로써 
**MemberServiceImpl** 은 **구체클래스에서는 일절 관여할 필요 없이**(생성자를 통해 어떤 구현체가 주입될지 알 수 없다) Repository 인터페이스만 알고있는 상태로 실행에만 집중할 수 있다.

AppConfig가 공연 기획자 역할을 한다.
구현체들은 배우들이다. 배우들은 다른 배우들은 신경 쓸 것 없이 자신의 배역(인터페이스)만 알고 실행(대본)에만 집중하면 된다.

애플리케이션의 사용 영역(Client)과 구성(Config) 영역이 나뉘게 되었다. 

---
## IoC
제어의 역전

* 기존에는 클라이언트 구현 객체가 스스로 구현 객체를 생성하고, 연결하고, 실행 하였다
* AppConfig가 등장함으로서 프로그램 제어권이 AppConfig에게 넘어갔다.

## DI 
의존관계 주입

> 의존관계 주입을 사용하면 정적인 클래스 의존관계를 변경하지 않고,
> 동적인 객체 인스턴스 의존관계를 변경할 수 있다.

* 정적 클래스 의존 관계 : 컴파일 타임에 확인할 수 있는 의존 관계 
* 동적 클래스 의존 관계: 런타임에 확인 할 수 있는 의존 관계
* DI 컨테이너 : 자바 객체들을 Bean 형태로 넣어두는 곳.

여기서 쓰이는 AppConfig 처럼 객체를 생성하고 의존관계를 관리해주는 역할을 하는 것을 **DI 컨테이너**(or IoC컨테이너)라고 한다!
(또는 어셈블러, 오브젝트 팩토리)

### 프레임워크 VS 라이브러리
* 내가 작성한 코드를 제어하고, 대신 실행하면 그게 바로 **프레임워크**!
* 반면에 내가 작성한 코드가 직접 제어의 흐름을 담당하면 그게 **라이브러리**!

---
## @Configuration
> 설정 정보로 사용할 클래스를 지정하는 Annotation

### @Bean
> Bean으로 사용할 메서드를 지정하는 Annotation

* @Bean이 붙은 메서드로부터 **반환되는 객체**들을 스프링 컨테이너에 등록한다
	* 이 객체들이 **스프링 빈**이다. 
	* Bean의 이름은 메서드명, value는 메서드의 반환값이다.

### ApplicationContext
> 스프링 컨테이너로서 등록된 Bean들을 관리한다

* `applicationContext.getBean("메서드명", 반환타입)` 을 통해 등록된 Bean을 꺼낸다

---
### 단위 테스트
> 스프링이나 컨테이너의 도움 없이 순수하게 자바 코드로 하는 테스트

</details>

<details><summary>7월 7일(목)</summary>

#### 오늘 한 일
- 알고리즘 풀기
- 스프링 핵심원리 기본편 강의 듣기

### Stack vs Deque
알고리즘을 풀다가 Stack을 사용하였는데 **SonarLint**가 Deque를 대신 쓰라고 알려줬다. 
![DFB702E1-A42C-41C8-98C6-52B90CEAFF50](https://user-images.githubusercontent.com/92678400/177833585-b351b818-0d21-46f3-8a75-d371b0437b48.png)


이유를 찾아보니 Stack의 메서드들은 모두 synchronized 메서드라서 모든 작업에 Lock이 걸리게 되어 성능이 떨어지기 때문이라고 한다. [Java 의 Stack 대신 Deque](https://tecoble.techcourse.co.kr/post/2021-05-10-stack-vs-deque/)

### 숫자인지 판별하기

String 또는 char 값이 한자리 숫자인지 판별할 때는

* String : `string.matches(“\\d”)`
* char : `Character.isDigit(char)` 

## BeanFactory 와 ApplicationContext

> **BeanFactory** 인터페이스에 부가 기능을 더한 것이 **ApplicationContext** 인터페이스

**BeanFactory** : 빈 조회하고 관리하는 걸 담당
**ApplicationContext** : 빈팩토리의 기능을 모두 상속 받아서 제공함. 거기에 + 
* 국제화 기능 : 한글파일, 영어 파일 등 나눠줌
* 환경변수 : 개발 환경별 설정들을 처리해줌
* 애플리케이션 이벤트
* 편리한 리소스 조회

등등 애플리케이션 개발 시 필요한 기능들도 제공. 그래서 BeanFactory를 이용할 일은 없고 ApplicationContext만 사용한다고 보면된다
이를 **스프링 컨테이너**라고 한다

### 상속관계의 Bean 조회
> 부모타입으로 Bean 조회 시 자식타입이 전부 같이 조회된다

## xml 설정
* xml 기반의 설정은 요즘은 잘 안쓰이지만 여전히 쓰는데도 있으니 알아두자.
* appConfig.java와 비교해보면 구조가 완전 똑같다
* .java 파일이 아닌 파일은 전부 resources로 들어가면 된다

## Bean 메타 정보 (BeanDefinition)
> 건드릴 일은 거의 없지만 이런 것도 있다~ 정도만 알아두자

* **scope** : 할당안되어있으면 **싱글톤** Bean이라는 뜻
* **lazyInit** : default로 Bean들은 Bean컨테이너가 만들어질 때 등록이 된다. 
lazyInit으로 설정하면 Bean을 실제로 사용하는 시점에 등록을 하게된다

## 싱글톤 패턴
```
public class SingletonService {

	private final static SingletonService instance = new SingletonService();

	private SingletonService() {
	}

	public static SingletonService getInstance() {
		return instance;
	}
}
```
* static 인스턴스 하나를 생성해놓고, 외부에서 `new`로 인스턴스를 새로 만들지 못하도록 **생성자를 private**으로 막는다
* 인스턴스를 사용할 때는 `getInstance()` static 메서드를 호출하도록 한다
 
**문제점**
* 의존관계상 클라이언트가 구체 클래스에 의존한다(DIP 위반)
* 테스트하기 어렵다
* private 생성자로 자식 클래스를 만들기 어렵다
-> 결론적으로 유연성이 떨어진다

> 스프링은 객체들을 싱글톤으로 관리하면서 싱글톤 패턴의 단점들은 제거하였다.
* 싱글톤 객체를 생성하고, static 메서드인 `getInstance()`를 통해 인스턴스를 꺼내는 과정 때문에 위의 문제점들이 생긴다. 
* Bean 컨테이너가 이러한 작업들을 다 처리해주기 때문에 애플리케이션 입장에서는 Bean 객체를 꺼내 쓰기만 하면 되므로 위의 문제점들이 해결된다.

### 싱글톤 방식의 주의점

**무상태로 설계해야한다**
* 특정 클라이언트에 의존적인 필드가 있으면 안된다
* 가급적이면 읽기만 가능해야하고, 특정 클라이언트가 값을 변경할 수 있는 필드가 있으면 안된다
* 스프링 빈의 필드에 **공유 변수**를 두면 안된다

### CGLIBS

@Bean 이 붙은 메서드마다 이미 스프링 빈이 존재하면 그 빈을 반환하고, 
존재하지 않으면 해당 메서드를 호출해서 빈을 새로 생성한다.
이렇게 싱글톤을 유지한다
 
### @Configuration 을 안붙이고 @Bean만 붙여둔다면?

CGLIBS가 적용되지 않아서
싱글톤이 깨진다 (ie:  memberRepository 가 여러번 호출 된다)

</details>

<details><summary>7월 9일(토) - ArrayDeque</summary>

### ArrayDeque

Stack, Queue를 사용하는 알고리즘을 풀다가 javadocs에서 ArrayDeque가 Stack이나 LinkedList 보다 더 빠르다는 설명을 보았다

![7FB11D6F-CD63-45BE-BBA2-E05819C95B92](https://user-images.githubusercontent.com/92678400/178099343-812f367b-dc56-4c91-941f-0354517ea9cf.png)


즉, ArrayDeque는 **Stack**과 **Queue** 둘 다로 쓰일 수 있다.

```java
Deque<Integer> queue = new ArrayDeque<>();
Deque<Integer> stack = new ArrayDeque<>();

for (int i = 1; i <= 3; i++) {
	queue.offer(i);
	stack.push(i);
}

for (int i = 0; i < 3; i++) {
	System.out.println(queue.peek() +"  " + queue.poll());
}
System.out.println("^ Queue\nv Stack");
for (int i = 0; i < 3; i++) {
	System.out.println(stack.peek() + "  " + stack.pop());
}
//////////////////////
1  1
2  2
3  3
^ Queue
v Stack
3  3
2  2
1  1
```

**값을 확인하거나 꺼낼 때**는 두 경우 모두 `peek/poll/pop` 을 사용한다
**값을 넣을 때** 어떤 메서드를 사용하냐에 따라 stack으로 동작할지, queue로 동작할지가 결정된다  
* `offer`로 값을 입력하면 **Queue**
* `push`  입력하면 **Stack**

![6E3E9760-60EE-4542-8379-6325DA0C6267](https://user-images.githubusercontent.com/92678400/178099347-eaa93646-fbd9-4c0b-936d-4683f5615749.png)

출처: [Baeldung](https://www.baeldung.com/java-array-deque)

**offer로 값을 넣을 경우**
* 초기값:  head, tail =0
* tail 위치에 값이 저장된 뒤, `tail index ++`
* pop/poll 할 경우 head 위치의 값이 null로 되고 `head index ++`
	* FIFO로 동작

![A5E1A665-0584-4665-9C98-7F58A10E2A50](https://user-images.githubusercontent.com/92678400/178099356-1aa463c2-8d8d-4c0d-8b9e-120618468c94.png)

**push로 값을 넣을 경우** (그림에서는 쉽게 설명하기 위해 0,1,2.. 순으로 설명한 듯 하다. 실제 코드는 15,14,13… 순으로 구현되어 있다)
* 초기값: `tail=0`, `head=15`(ArrayDeque default 사이즈가 16)
* head 위치에 값이 저장된 뒤 `head index--`
* pop/poll는 Queue에서와 동일하다
	* 여기서는 뒤에서부터 넣었기 때문에 LIFO로 동작하게 된다

![93A932EB-ED5D-4A23-9ED2-D423E3175E48](https://user-images.githubusercontent.com/92678400/178099365-66232a9a-40e1-42f9-ba9e-c8a68bedc98a.png)


</details>
<br>
<details><summary>7월 11일(월)</summary>

### Array - deep copy

배열을 **deep copy** 하는 방법 ( 참조값이 다른 아예 새로운 배열을 만든다)
* `array.clone()`
* `Arrays.copyOf(복사할 배열, 새 배열 길이)`
* `Arrays.copyOfRange(복사할 배열, 시작 인덱스(포함), 종료 인덱스(미포함)`

### 객체를 특정 필드를 기준으로 정렬하기

객체를 특정 필드를 기준으로 정렬하려면 다음과 같이 구현한다

1. 클래스 생성 시 Comparable 인터페이스를 구현하도록 한다
```java
class Point implements Comparable<Point> {

	private final int x;
	private final int y;

	public Point(int x, int y) {
		this.x = x;
		this.y = y;
	}
```
 
2. `compareTo()` 메서드를 override 하여 구현한다
```
@Override
public int compareTo(Point point) {
	if (this.x == point.x) {
		return this.y - point.y;
	}
	return this.x - point.x;
}
```
	* x를 기준으로 정렬하되, x값이 일치하는 경우에는 y 값을 기준으로 정렬한다는 의미이다.
	* `return this.x-point.x` : 오름차순
	* `return -(this.x-point.x)` : 내림차순

3. `List<Point>` 를 생성하고 `Collections.sort()` 을 이용해 정렬한다

---
## 의존 관계 주입 방법
### 생성자 주입
> 생성자에 @Autowired를 달아주면, 파라미터의 객체들을 빈 컨테이너에서 찾아서 주입한다.
> 항상 생성자 주입을 먼저 사용하고, 필요한 경우에만 다른 방법을 적용하자

* 생성자가 하나일때는 @Autowired 를 생략하여도 된다.
* 빈을 등록하면서 의존성 주입도 바로 같이 일어난다
* 생성자 호출 시점에 딱 한 번만 호출되는 것이 보장된다(**불편**)
* Bean을 등록하려면 객체를 생성해야하기 때문에, 등록 단계에서 바로 의존성이 주입된다.

### 수정자(setter) 주입
* 외부에서 의존성을 건드릴 수 있기 때문에 추천하지 않는 방법
* 선택, 변경 가능성이 있는 의존관계에 사용

### 필드 주입
`@Autowired private final MemberRepository memberRepository`
* 외부에서 조작을 할 수 없어서 테스트가 힘들다. 차라리 setter 주입이 낫다.
* **테스트코드** 내에서와 같은 특수한 경우에만 쓰고, 애플리케이션 내에서는 쓰지말자

---
## @Autowired 옵션
#### required = false
```java
@Autowired(required = false)
public void setNoBean1(Member noBean1) {
	System.out.println("noBean1 = " + noBean1);
}
```
	* `required = false` 일때는 Bean이 없으면 메서드 자체가 실행되지 않는다 
	* default인 `required = true` 일때는 Bean 이 없으면 에러가 발생한다.

#### @Nullable
```java
@Autowired
public void setNoBean2(@Nullable Member noBean2) {
	System.out.println("noBean2 = " + noBean2);
}

```
	* @Nullable이 붙으면 Bean이 없어도 @Autowired(required=true)로 인한 에러가 발생하지 않고 null이 대신 들어간다.
	* 생성자 주입에서도 특정 파라미터는 꼭 필요하지 않을 때 @Nullable을 사용할 수 있다

---
### 조회 Bean 이 2개 이상일 때
@Autowired는 타입으로 빈을 조회한다.
같은 타입의 빈이 2개 이상 있을 경우, 예를 들어 **DiscountPolicy** 타입이 **FixedDiscountPolicy**, **RateDiscountPolicy** 두 개가 모두 빈으로 등록되어 있을때

1. @Autowired **필드 또는 파라미터 명**을 선택할 빈의 이름으로 지정한다
> 생성자의 파라미터를 `DiscountPolicy rateDiscountPolicy` 형태로 지정하면 RateDiscountPolicy가 주입된다.

2. **@Qualifier** 을 사용한다
	*  Bean을 등록할 때 식별자를 달아놓는다.
```java
@Bean
@Qualifier("mainDiscountPolicy")
public DiscountPolicy discountPolicy(){..}
```
	* 빈을 사용할 때도 Qualifier를 달아줘야한다
	`@Qualifier("mainDiscountPolicy") DiscountPolicy discountPolicy`

3. **@Primary** 를 사용한다
> 빈 등록 시 @Primary를 붙여준다
 
---

### 커스텀 Annotation
```java
@Target({ElementType.FIELD, ElementType.METHOD, ElementType.PARAMETER, ElementType.TYPE, ElementType.ANNOTATION_TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Inherited
@Documented
@Qualifier("mainDiscountPolicy")
public @interface MainDiscountPolicy {
}
```


### Map, List 로 여러 빈 조회

```java
private final Map<String, DiscountPolicy> policyMap;
private final List<DiscountPolicy> policies;

@Autowired
public DiscountService(Map<String, DiscountPolicy> policyMap,
	List<DiscountPolicy> policies) {
	this.policyMap = policyMap;
	this.policies = policies;
	System.out.println("policyMap = " + policyMap);
	System.out.println("policies = " + policies);
}
```

* 이렇게 하면 등록된 `Bean`들 중 **DiscountPolicy** 타입 빈들이 Map과 List에 담기게된다.
* 그리고 아래 메서드와 같이 다형성을 이용할 수 있게 된다.

```java
public int discount(Member member, int price, String discountCode) {
	DiscountPolicy discountPolicy = policyMap.get(discountCode);
	return discountPolicy.discount(member, price);
}
```

</details>

<details><summary>7월 12일(화) - Spring 핵심원리 기본편 끝</summary>

### DFS, BFS
> 그래프를 순환하는 두가지 방법

아래와 같은 이진 트리가 있을 때

![6B91DE63-01FC-431D-B90C-551DB849AD1B](https://user-images.githubusercontent.com/92678400/178539766-6a0f156b-83a6-4f4d-a0f8-40aabce98372.png)

* **DFS**(Depth-First Search) : `1 2 3 4 5 6 7` 순으로 조회

말 그대로 가장 깊이 까지 내려간 다음에 옆 노드를 탐색한다

**Stack** 또는 **재귀함수**로 구현한다

* **BFS**(Breadth-First Search) : `1 2 5 3 4 6 7` 순으로 조회

root 에서 가까운 노드들 부터 먼저 탐색한다

**Queue**를 이용해서 구현한다

> 이제 막 구현 방법을 이해한 상태라 어떤 탐색법을 어떤 타입의 문제에 사용하는건지는 문제들을 풀어봐야 정리가 될 것 같다.

## 빈 생명주기 콜백
### 스프링 빈의 이벤트 라이프사이클
> 컨테이너 생성 
> -> Bean 생성,등록(+생성자 의존관계 주입) -> 의존관계 주입(필드, setter) 
> -> **초기화 콜백** -> 애플리케이션에서 빈 사용 -> **소멸 전 콜백** 
> -> 스프링 종료
 
**생성과 초기화 단계를 분리하는게 좋다**
* **생성 단계**에서는 생성에 필수적인 (내부 값을 변경하는 등의 단순한, 가벼운) 작업을 하고,
* 외부와 커넥션을 맺는 등의 무거운 동작을 하는 코드는 **초기화 단계**에 두도록 한다.

### 초기화, 소멸 메서드 지정
**방법 1. InitializingBean, DisposableBean**
> 이 두 인터페이스를 구현하여 초기화, 소멸 메서드를 만들어줄 수 있지만 스프링 초기에 만들어진 방법이라 잘 쓰이지 않는다

**방법 2. @Bean(initMethod = “init”, destroyMethod = “close”)**
> 빈 등록 시점에 초기화와 소멸 메서드를 지정해줄 수 있다

**방법 3. ✅ @PostConstruct, @PreDestroy 사용**
> 이 방법을 사용하도록 한다. 해당 메서드에 어노테이션만 붙이면 끝난다. 
> 다만 코드를 고칠 수 없는 외부 라이브러리에 대해서는 방법2를 쓰면 된다.

---
## 빈 스코프
### Singleton, Prototype

* **싱글톤** : 스프링 컨테이너의 시작시 빈 초기화 까지 전부 진행된 뒤,  컨테이너가 종료될 때 까지 유지된다. 가장 넓은 범위의 스코프이다. 
* **프로토타입** : 스프링 컨테이너 시작시 **빈 생성**, **의존관계 주입** 까지 해준 뒤, 빈을 사용할 때 **초기화** 메서드를 호출한다. 그리고 그 뒤로는 컨테이너에서 일절 관리해주지 않는다

#### ObjectProvider
> **Dependency Lookup**(DL; 의존관계 탐색 기능) 제공. `ac.getBean()`와 같다.

딱 의존 관계 탐색( i.e. 빈 꺼내기)만 하면 될 때는 ApplicationContext를 통째로 불러올 필요 없이 **ObjectProvider**를 사용하면 된다. `provider.getObject()`

```java
private final ObjectProvider<PrototypeBean> prototypeBeanProvider;

// 생성자 + @Autowired

public int logic(){
	PrototypeBean bean = prototypeBeanProvider.getObject()
	...
}
```

**싱글톤으로 빈 안에서 프로토타입이 자동 주입된다면**?
* 싱글톤 빈의 의존성 주입이 처음 빈 생성 시 한번 밖에 안 일어나기 때문에 요청이 여러번 와도 처음에 만들었던 프로토타입 인스턴스를 계속 사용하게 된다. 즉, 프로토타입 빈도 싱글톤 빈처럼 사용된다.
* 이를 방지하려면 프로토타입 빈은 매번 새로 호출되도록 해줘야한다.
 
## 웹 스코프
### request 
웹 요청이 들어오고 나갈 때 까지 유지된다. 각각의 HTTP 요청마다 별도의 빈 인스턴스가 생성된다. 
`@Scope("reqeust")`

* Controller 단에서 request scope 빈을 자동주입하게 되면, 컨테이너가 생성되는 단계에서는 request가 아직 오지 않은 상태이기 때문에 에러가 발생한다. 이 경우 이전에 다룬 **ObjectProvider**를 이용해 꺼내면 된다.     

* 더 편한 방법으로는, 의존 관계 주입시 가짜 객체인 **Proxy 객체**를 넣어두고, 빈을 꺼내서 객체의 메서드를 호출 할 때 실제 객체를 불러오는 방법이 있다.
`@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS`


* 그 외 session, application, websocket scope 가 있다

</details>

<details><summary>7월 13일(수) - 스프링 MVC 1편 시작 </summary> 

**웹서버** : 정적인 리소스만 제공
Nginx, Apache 등이 해당

**웹 애플리케이션 서버(WAS)** : 웹서버 기능 포함 + 애플리케이션 로직 수행
Tomcat, Jetty 등이 해당
  
> WAS로 웹서버를 대체할 수 있지만, **비싼 애플리케이션 로직**이 정적 리소스 때문에 지장을 받을 수 있게 된다.<br>
> 또한, WAS 장애시 오류 화면 조차도 보여줄 수 없게 된다.

* 데이터(API) 만 주고받는거면 WAS만 있어도 된다.

## 서블릿
HTTP 요청이 들어올 때 TCP/IP 연결 부터 HTTP 메시지 파싱, HTTP 응답 생성 등 웹 계층과 관련된 모든 처리를 다 해준다. 덕분에 우리의 코드는 비즈니스 로직 실행에만 집중하면 된다

WAS 안에는 **서블릿 컨테이너**가 있다.
* 서블릿 객체의 생명주기(생성, 초기화, 호출, 종료)를 관리
* 서블릿 객체는 **싱글톤**으로 관리된다! (HTTP request, response와 별개)
	* HTTP request, response는 매번 새로운 인스턴스가 생성된다.

**Thread** <br>
서블릿 객체를 호출하는 주체

각 요청마다 쓰레드(스레드?)가 생성되어 서블릿 객체를 호출한다.

문제는 Thread **생성 비용이 비싸다**는 것! 요청이 왔을 때마다 새로 생성하면 응답속도가 늦어진다.

그 대안으로 WAS는 **Thread Pool**을 활용한다.

풀에 쓰레드를 미리 만들어 채워놓고, 요청이 오면 풀에서 하나씩 꺼내어 할당하게된다. 사용이 끝난 쓰레드는 풀에 다시 반납된다.

---
#### HTTP request 상세 로그 보기
application 파일에 아래 옵션 추가

`logging.level.org.apache.coyote.http11=debug`

* 운영 서버에서는 성능 저하를 발생시킬 수 있기 때문에 개발 단계에서만 사용하자

### HttpServletRequest

request가 살아있는 동안 **임시 저장소 활용**<br>
`request.setAttribute(name, value)`

**세션 관리**<br>
`request.getSession(create : true)`

**쿼리 파라미터 꺼내기**<br>
`request.getParameterNames()`<br>
`request.getParameter(“파라미터명”)`<br>
`request.getParameterValues(“파라미터명”)` : 중복 값이 있을 때 다 꺼낸다<br>
예) `username=bc&username=honeySleepr`

**JSON 형식의 body 꺼내기**

ObjectMapper를 직접 사용하여 아래와 같이 꺼내서 객체에 담을 수 있다.
```java
ServletInputStream inputStream = request.getInputStream();
String messageBody = StreamUtils.copyToString(inputStream, StandardCharsets.UTF_8);
// messageBody = { "username" : "bc", "age" : 20}

HelloData helloData = objectMapper.readValue(messageBody, HelloData.class);
```

내부 로직은 이렇고, 사실 이렇게 안하고 메서드 파라미터로 바로 객체(HelloData)를 넣어서 바로 값을 객체 필드로 받을 수 있다

### HttpServletResponse
다양하게 제공되는 메서드를 활용해 응답을 세팅해줄 수 있다.

**상태값 세팅**<br>
`response.setStatus()` 

**헤더 세팅**<br>
`response.setHeader()`

**쿠키 세팅**
```java
Cookie cookie = new Cookie("MyCookie", "good");
response.addCookie(cookie);
```

**리다이렉트(redirect) 시키기**

`response.sendRedirect(“url”);`

---

### 스프링 MVC 프레임워크

**요약**
1. FrontController에서 HTTP 요청을 받는다
2. **Handler Mapping**에서 요청된 url에 맞는 **Handler**(=Controller)를 찾는다 
```java
private final Map<String, Object> handlerMappingMap = new HashMap<>();

handlerMappingMap.put("url1", new Controller1());
handlerMappingMap.put("url2", new Controller2());
handlerMappingMap.put("url3", new Controller3());
```
	* handlerMapping은 위와 같은 맵에서 url을 key로 주고 해당되는 컨트롤러를 꺼내는 방식과 유사하게 작동한다고 보면된다.
	* 차이점은 Map이 아니라 Bean 컨테이너에서 해당되는 Bean을 꺼내오거나, 해당되는 Annotation이 붙어있는 Bean을 꺼내오는 방식으로 작동한다는 것이다.

3. 찾은 핸들러를 실행할 수 있는 **Handler Adapter**도 찾는다
4. 핸들러 어댑터를 통해 핸들러를 실행하여 **ModelAndView**를 반환한다.
5. **ViewResolver**를 호출하여 **View**를 반환한다 
6. View를 렌더링하여 응답을 보낸다.


**HandlerMapping** (우선 호출 되는 순서대로)
1. RequestMappingHandlerMapping : 애노테이션 기반의 컨트롤러인 @RequestMapping에서 사용
2. BeanNameUrlHandlerMapping : 스프링 빈의 이름으로 핸들러(Bean)를 찾는다.

**HandlerAdapter** (우선 호출 되는 순서대로)
1. RequestMappingHandlerAdapter : 애노테이션 기반의 컨트롤러인 @RequestMapping에서 사용
2. HttpRequestHandlerAdapter : HttpRequestHandler를 구현하는 객체에 사용된다
3. SimpleControllerHandlerAdapter : Controller 인터페이스를 구현하는 객체에 사용된다 
---

</details>


<details><summary>7월 14일(목)</summary>

#### 오늘 한 일
* 알고리즘 풀이(DFS, BFS)

확실히 graph와 stack, queue등을 직접 그려보면서 풀면 이해가 훨씬 잘 된다.

<img src="https://user-images.githubusercontent.com/92678400/179042064-9cca1f33-7011-421e-af3b-cb0430dd6555.jpeg" width="300px" />
</details>

<details><summary>7월 15일(금)</summary>
<br>

> 알고리즘만 풀다보니 학습 기록을 하기가 쉽지 않다<br>
한 문제에만 국한되는 풀이를 적자니 별로 의미가 없는 것 같고, 해당 유형의 문제를 푸는 공통적인 방법을 정리하자니 아직 완전히 이해한 게 아니라서 말로 풀어쓰는게 어렵다<br>
현재는 풀이를 정리하는 것 보다는 많이 풀어보는게 더 효과적일 것 같아서 알고리즘에 대한 TIL에는 시간을 할애하지 않으려고 한다

### DFS 활용 알고리즘

![AA9055F6-5ABB-47D8-AE6F-A43639CF2B2E](https://user-images.githubusercontent.com/92678400/179249503-b23c1b3c-197d-473a-bae7-b5f72f86b910.png)


</details>


<details><summary>7월 17일(일)</summary>

### @RequestMapping
> 클래스나 메서드에 `@RequestMapping(“url”)` 형태로 사용한다. 해당 url으로 요청이 오면 해당되는 메서드가 호출된다.<br>
> `@RequestMapping({“url1”, “url2”})`형태로 여러개의 매핑도 가능하다

위의 HanderMapping 목록에서 우선순위 1순위인  **RequestMappingHandlerMapping**은 스프링 컨테이너에 등록된 Bean 중에 `@Controller` 또는 `@Component + @RequestMapping`이 붙어있는 클래스를 찾는다 

### Model
> ModelAndView 객체를 생성하지 않고 모델을 만든다

사용 전
```java
public ModelAndView save(){
ModelAndView mav = new ModelAndView("save-result");
mav.addObject("member", member);
return mav;
}
```

사용 후
```java
public String save(Model model){
model.addAttribute("member", member);
return "save-result";
```

### war, jar 차이

**war**<br>
톰캣 같은 WAS를 별도로 설치하는 경우, 또는 jsp를 사용할 경우에 주로 사용한다

**jar**<br>
내장 톰캣으 어플레케이션을 구동하는 경우 사용한다

### 로깅(logging)
> 사용할 클래스에 @Slf4j를 붙여주고 `log.debug("name is {}", name)` 형태로 사용한다

> 로깅은 최적화가 되어있기 때문에 일반 `System.out` 에 비해 수십배 이상 성능이 뛰어나다. 

SLF4J는 인터페이스, 구현체는 logback, log4j 등등.

스프링 부트는 logback을 기본으로 사용한다. 

**주의** : 위의 `{}`를 사용하는 형식 대신 `(”name is” + name)` 형태로 사용하면, 해당 **레벨의 로그 출력 여부와 상관없이 불필요한 String 연산이 발생**한다. 중괄호를 쓰는 문법을 사용하도록 하자.

#### 로깅 레벨 설정
> Level : Trace > Debug > Info > Warn > Error<br>
> 일반적으로 **개발에는 Debug**, **운영에는 Info** 레벨로 설정한다.

application 설정 파일에 `logging.level.패키지경로=레벨` 를 추가해주면 된다
* ex: `logging.level.com.bc=debug`
* default는 info이다
* Trace 쪽으로 갈 수록 더 큰 포괄적인 범위이다

### @PathVariable
> url의 경로 변수를 사용한다
```java
@GetMapping("/mapping/{변수명}")
public String mappingPath(@PathVariable(“변수명”) String data){
...}
```

* 변수명과 파라미터 이름이 같으면(i.e. data 대신 userId로 하면) `@PathVariable String 변수명`만 입력해줘도 된다. 

### Mapping 옵션 : params, headers, consumes, produces
> 순서대로 각각 특정 **url 파라미터**, **요청 header**, **요청 header content-type**, **요청 header accept-type**이 일치해야 해당 메서드로 매핑된다.

ex: `@GetMapping(value = “/mapping-header”, headers = “mode=debug”)`
-> `mode=debug` header가 있어야 매핑이 된다.

### @RequestHeader
> MultiValueMap을 통해 header를 전부 받거나, 헤더의 key를 명시하여 header 하나만 가져올 수도 있다.

#### header 전부 가져오기
```java
public String headers(@RequestHeader MultiValueMap<String, String> map){...}
```
* **MultiValueMap** : 같은 key에 대해 여러 value가 저장 될 수 있다
	* `map.get(“키값”)`을 하면 **List**가 반환된다.

#### header 하나 가져오기
`@RequestHeader(“host”) String host`
* 여기서도 key 값과 파라미터 변수명이 일치하면 `(“host”)` 부분은 생략가능

### @RequestParam
> HttpServletRequest를 사용하지 않고 파라미터로 입력값을 받을 수 있다.

사용 전
```java
public ModelAndView save(HttpServletRequest request) {
	String username = request.getParameter("username");
	...}
```

사용 후
```java
public ModelAndView save(
	@RequestParam("username") String name,
	@RequestParam int age,
	@RequestParam(required = false) String gitId,
	@RequestParam(defaultValue = "guest") String id
) {..}
```

* GET 요청의 **쿼리 파라미터**와 POST 요청의 **HTML form** 둘다 **request parameter**에 해당된다
* key값과 파라미터 변수명이 같다면 `(“username”)` 부분은 생략해도 된다

</details> 
<br>
<details><summary>7월 18일(월) - Spring MVC 1편 끝</summary>

### @ModelAttribute
> **요청 파라미터**를 바로 객체의 필드에 넣어준다

* 객체의 필드에 매핑이 되기 위해서는 해당 필드들에 값을 주입해주는 **생성자** 또는 **Setter**가 있어야 한다(이때 생성자의 접근제어자가 **private**이어도 작동한다)
* required 옵션을 따로 설정하지 않으면 default가 true이기 때문에, @ModelAttribute를 적용한 객체에 `username`이라는 필드가 있는데 request parameter로 해당 값이 넘어오지 않으면 에러가 발생하며 나머지 정상적인 값들도 **매핑이 되지 않는다**
* 반대로 필드에 없는 값이 넘어오는건 괜찮다 (매핑이 안될 뿐)
* **@ModelAttribute도 생략할 수 있다**
	* 파라미터가 String, int, Integer 같은 단순 타입일 경우 Annotation이 없으면 **@RequestParam**으로 인식되고
	* 나머지 타입(ex: 내가 만든 객체)들은 **@ModelAttribute**으로 인식된다

### @RequestBody
> **Http message body**를 파라미터에 담는다

* 객체의 필드에 매핑되기 위해서는 **기본생성자(인자가 없는 비어있는 생성자; 접근제어자 상관 없음)가 있어야 한다**
* 신기하게도 필드를 직접 세팅하는 Setter나 생성자가 따로 없어도 정상 작동한다
	* Setter 없이 Getter만 있어도 getter 메서드 이름을 통해 필드명을 찾아서 값을 할당해준다고 한다 [Spring @RequestBody에 기본생성자만 필요하고 Setter는 필요없는 이유 - 2](https://blogshine.tistory.com/446)
*  @ModelAttribute 과는 다르게, 객체에 `username` 필드가 있을 때 request body로 해당 값이 넘어오지 않아도 에러가 나지 않는다.

### @ResponseBody
> 메서드에 달아주면 객체를 return 할 경우 JSON 형식으로 바꿔준다
> @RestController에 포함되어있다

### @ResponseStatus
> ResponseEntity를 안쓰고도 HTTP Status를 응답에 넣을 수 있다

메서드에 `@ResponseStatus(HttpStatus.CREATED)` 형태로 달아준다

### HTTP 메세지 컨버터
> `@RequestBody`, `@ResponseBody`, `HttpEntity` 가 사용되는 HTTP 메시지를 처리하는 역할을 한다.  
> **Arguement Resolver**에서 호출된다 

* **@RequestBody 요청**
	* JSON 요청 -> HTTP 메시지 컨버터 -> 객체
* **@ResponseBody 응답**
	* 객체 리턴 -> HTTP 메시지 컨버터 -> JSON 응답

### Arguement Resolver
> 핸들러(컨트롤러)가 필요로 하는 다양한 파라미터들을 생성하여 컨트롤러에 넘겨준다
> **RequestMappingHandlerAdapter** 에서 호출된다

### ReturnValueHandler
> Argument Resolver와 비슷한데 응답 값을 변환하고 처리한다

* HTTP 메시지 컨버터 위치
[image:AD498D74-05FF-447E-A57B-EB82F3E629CF-6803-000015C93E2A71EC/4FDAB337-8287-4F19-BD4C-185D29768742.png]

* SpringMVC 전체 구조
[image:8CC086C5-B178-4AE4-A138-C18EED49BF9E-6803-000015C97BE7B4DD/B4FF35B5-112C-4AEC-8650-20626A3A47B6.png]

### PRG (Post, Redirect, Get)
> Post 후에 새로고침을 할 경우 직전의 Post 요청이 중복으로 요청되는 걸 막기 위해   
> Post -> Redirect -> Get 형태로 리다이렉트 시키는 방법

---
**Spring MVC 1편 강의 끝**  
View 페이지와 관련된 부분들은 당장은 나에게 필요가 없다고 판단해서 건너뛰었다.
 
</details> 

<details><summary>7월 19일(화)</summary>

**오늘 한 일**
* 알고리즘 풀기(DFS, BFS 유형)

</details> 

<details><summary>7월 20일(수)</summary><br>

**오늘 한 일**
* 알고리즘 풀기(DFS, BFS 유형)

</details> 

<details><summary>7월 21일(목) - Spring MVC 2편 시작</summary><br>

**오늘 한 일**
* 오브젝트 1시간 읽기
* 알고리즘 풀기
* Spring MVC2 강의 보기(검증 부분)

## 스프링 MVC 2편

> Thymeleaf 를 쓰는 부분은 거의 건너뛰었다

### BindingResult
> 검증 오류를 보관하는 객체

* 메서드 인자에서 @ModelAttribute 객체 바로 다음에 위치해야한다
* `BindingResult`가 없는 상태에서 `@ModelAttribute`에서 데이터 바인딩 오류가 나면 컨트롤러가 호출되지 않는다(= 400에러 화면이 표시된다)
* `if(bindingResult.hasErrors())`를 이용해 error가 발생한 경우 특정 로직을 실행하도록 할 수 있다 (ex: 원래 페이지로 redirect)

##### TypeMismatch (타입 변환 에러)
> int 필드에 String을 입력했을 때와 같이 타입 변환이 실패했을 때 발생한다

이때 기본 오류 메시지가 아닌 커스텀 메시지를 만들려면
`messages.properties` 에 다음 내용을 추가한다
```java
typeMismatch.java.lang.Integer=숫자를 입력해주세요.
typeMismatch=타입 오류입니다.
```
다른 파일에 만들어주고 싶다면 application 설정 파일에 `spring.messages.basename=파일명`을 추가하고
`파일명.properties` 파일을 생성하여 위와 똑같이 해준다
 

### Bean Validation

build.gradle에 다음 의존성을 추가해주면
`implementation ‘org.springframework.boot:spring-boot-starter-validation’`

스프링 부트에서 자동으로 `LocalValidatoryFactoryBean`을 글로벌 Validator로 등록한다 -> Annotation 기반의 검증기

객체에 **@Validated** 또는 **@Valid**를 붙여주면, 해당 객체에 대해서 Validator가 작동하게 된다

* @Validated : Spring 프레임워크의 기능
* @Valid : Java 표준 기능. Spring 외의 다른 프레임워크에서 사용할 수 있다
> 어느걸 쓰던 상관없지만, **@Validated**에는 **groups** 기능이 포함되어 있다

* groups는 각 필드에 걸리는 조건을 실행되는 메서드에 따라 나눌 수 있는 기능인데, 실무에선 잘 쓰이지 않는다. 이 방법 대신에 상황에 따라 DTO를 나누는 방법이 사용된다

##### 검증 로직 순서

1. @ModelAttribute에 의해 객체의 필드에 Request Parameter 값들이 입력된다  
2. 1에서 타입 변환에 실패하여 값 입력이 실패하는 경우 **FieldError**가 추가된다   
3. 1에서 <u>타입 바인딩에 성공한 경우에만</u> Validator가 작동한다  

요약 : @ModelAttribute -> 필드 타입으로 변환 시도 -> 변환 실패 시 FieldError, 성공 시 BeanValidation 검사
 

</details> 

<details><summary>7월 24일(금)</summary><br>

**오늘 한 일**
* 오브젝트 1시간 읽기
* 알고리즘 1 문제
* MVC 2 강의 보기

의존성은 Web -> Domain 방향으로 단방향이어야 한다
즉, Web이 Domain에 의존하도록 해야지, **Domain이 Web에 의존하면 안된다**!

* classA가 classB에 “의존한다” 라는 건 다음과 같다
	* classA가 classB를 “알고 있다”
	* classA가 classB를 “참조한다”
	* classA가 classB를 인자 또는 필드로 가지고 있다 : `ClassB classB`
	* classA에서 classB 객체를 생성한다 : `ClassB b = new ClassB(..)` 

---
## 쿠키🍪

* 영속 쿠키 : 지정된 만료 날짜 까지는 브라우저가 종료되어도 남아있는 쿠키
* 세션 쿠키 : 브라우저를 끄면 사라지는 쿠키

##### @CookieValue
메서드 인자로 쿠키를 받는다
```java
@GetMapping("/")
public String homeLogin(@CookieValue(name = "memberId", required = false) Long memberId)
```

#### 쿠키의 보안 문제 

* 쿠키 값은 임의로 변경할 수 있다
* 쿠키에 저장된 정보는 쉽게 노출될 수 있다

### @SessionAttribute
> 메서드 인자에서 session 데이터를 바로 꺼내볼 수 있다
`@SessionAttribute(name = SessionConst.LOGIN_MEMBER, required = false) Member loginMember`

##### TrackingModes
브라우저를 새로 시작하고 처음 로그인하면 URL 뒤에 `;jsessionId=..` 가 붙는다  
이건 브라우저가 쿠키를 지원하지 않는 경우를 위해 쿠키 대신 URL을 통해 세션을 유지하는 방법이다.  
URL 전달 방식을 끄려면 application.properties 파일에 다음 내용을 추가해주면 된다  
`server.servlet.session.tracking-modes=cookie`

##### 세션 타임아웃 설정
`application.properties` 파일에서
`server.servlet.session.timeout=60`
	* 분 단위로 설정(최소 60s 부터)
	* 지정된 시간 동안 Http 요청이 없으면 세션이 지워지고, 요청이 있으면 해당 요청 시간을 기준으로 타임아웃 시간이 다시 리셋된다

> 세션은 **메모리**에 저장되기 때문에 최소한의 정보만을 저장해야한다

</details> 
<br>
<details><summary>7월 25일(월)</summary><br>

### Union-Find 알고리즘 (aka Disjoint-set 알고리즘)
> 그래프에서 두 개의 노드가 서로 같은 그래프에 속해 있는지 판별하는 알고리즘

```java
private void union(int a, int b) {
	if (find(a) != find(b)) {
		arr[find(a)] = find(b);
	}
}

private int find(int i) {
	if (i == arr[i]) {
		return i;
	}
	arr[i] = find(arr[i]);
	return arr[i];
}
```
---

## 필터, 인터셉터 
> 필터는 서블릿의 기능이고 인터셉터는 스프링 기능이다
> AOP로도 필터/인터셉터의 기능을 대체할 순 있지만, 웹과 관련된 공통관심사를 처리할 때는 웹관련 기술들이 함께 제공되는 서블릿 필터나 인터셉터를 사용하는 게 낫다.

### 서블릿 필터
> 문지기 역할을 한다  
> HTTP 요청 -> WAS -> **필터** -> 서블릿 -> 컨트롤러
> 필터에 걸리게 되면 서블릿 자체가 호출되지 않고 막힌다 

##### doFilter()
> Http 요청이 올때마다 먼저 호출된다


##### 필터 구현 순서

1. `javax.servlet` 패키지의 `Filter` 인터페이스를 구현하는 클래스를 생성한다 
2. `doFilter()`를 오버라이딩 하여 필터 로직을 구현한다 
	* 이때 `chain.doFilter(reqeust,response)`를 호출해 줘야 다음 필터를 호출하거나, 필터가 없으면 서블릿을 호출하게 된다. 
	* 이걸 안해주면 서블릿->컨트롤러가 호출이 안되기 때문에 페이지가 다음 단계로 넘어가질 않는다 
3. 프로젝트 root 경로에 `@Configuration`을 붙인 Config 클래스를 생성한다
4. FilterRegistrationBean을 사용해 필터를 등록한다
```java
	@Bean
	public FilterRegistrationBean logFilter() {
		FilterRegistrationBean<Filter> filterBean = new FilterRegistrationBean<>();
		filterBean.setFilter(new LogFilter());
		filterBean.setOrder(1);
		filterBean.addUrlPatterns("/*");

		return filterBean;
	}
}
```
	* `filterBean.setFilter(new LogFilter())` : 1에서 생성한 클래스를 필터로 등록


### 인터셉터
> 필터가 서블릿이 제공하는 기능인 반면 인터셉터는 스프링 MVC의 기능이다  
> 필터보다 정교하고 다양한 기능을 지원한다     
> HTTP 요청 -> WAS -> 필터 -> 서블릿 -> **인터셉터** -> 컨트롤러  

1. `HandlerInterceptor` 인터페이스를 구현하고, 필요한 메서드들을 오버라이딩 한다
	* `preHandle()` : 컨트롤러 요청 전에 호출된다
	* `postHandle()` :  컨트롤러 요청 후에 호출된다. 단, **컨트롤러에서 예외 발생 시 호출되지 않는다**!
	* `afterCompletion` : 뷰가 렌더링 된 이후에 호출된다. **컨트롤러 예외 여부와 상관없이 항상 호출된다**
2. `WebMvcConfigurer`를 구현하는 Config 클래스를 만들어 `addInterceptor`에 1에서 만든 클래스를 추가한다
```java
@Override
public void addInterceptors(InterceptorRegistry registry) {
	registry.addInterceptor(new LogInterceptor())
		.order(1)
		.addPathPatterns("/**")
		.excludePathPatterns("/css/**", "/*.ico", "/error");
}
```

> 서블릿 필터보다 인터셉터가 사용하기 편리하다!

### ArgumentResolver
> 메서드 파라미터에 커스텀 Annotation을 적용할 수 있게 해준다  

기존에 `httpRequest.getSession() -> session.getAttribute() -> Member loginMember` 형태로 꺼내야했던 것을  
메서드 파라미터에서 `@Login Member loginMember` 형태로 바로 받을 수 있다  

1. 원하는 Custom Annotation을 생성한다
```java
@Target(ElementType.PARAMETER)
@Retention(RetentionPolicy.RUNTIME)
public @interface Login {
}
```
	* `@Target` : 해당 어노테이션을 파라미터에 사용하도록 설정
	* `@Retention` : 리플렉션 등을 활용할 수 있도록 Runtime 까지 어노테이션 정보가 남아있도록 설정 (??)
2. `HandlerMethodArgumentResolver` 인터페이스를 구현하는 클래스를 생성하고 메서드들을 오버라이딩 한다
	* `supportsParameter` :  호출되는 컨트롤러의 메서드에서 지정된 타입의 파라미터가 쓰이는지 확인한다. true가 반환되는 경우에만 `resolveArgument()` 메서드가 호출된다
		* 처음 한번만 실행 되고 이후로는 캐쉬된 값을 사용하기 때문에 호출되지 않고 바로 `resolveArgument()`가 호출된다
```java
/* 메서드의 파라미터에 @Login이 붙어있는가 확인 */
boolean hasLoginAnnotation = parameter.hasParameterAnnotation(Login.class);

/* 메서드 파라미터의 타입이 Member 타입인가 확인 */
boolean hasMemberType = Member.class.isAssignableFrom(parameter.getParameterType());
return hasLoginAnnotation && hasMemberType;
```
	* `resolveArgument` : 컨트롤러 호출 직전에 호출되어 필요한 파라미터 정보를 생성해준다. 여기서는 @Login이 붙어있는 파라미터에 넣어줄 값을 찾아서 반환해준다. 이 값은 session에 있는 Member 인스턴스이므로 `return session.getAttribute(SessionConst.LOGIN_MEMBER);`
 
3. `WebMvcConfigurer`를 구현하는 Config 클래스를 생성한다
4. `addArgumentResolvers`메서드를 오버라이딩 하여 2에서 생성한 클래스를 등록한다
```java
@Override
public void addArgumentResolvers(List<HandlerMethodArgumentResolver> resolvers) {
	resolvers.add(new LoginMemberArgumentResolver());
}
```

</details> 

<details><summary>7월 26일(화)</summary><br>

### TreeSet

> 입력된 데이터들이 **정렬** 되는 Set 인터페이스의 구현체  
> pollFirst, pollLast 메서드가 구현되어 있다
> 생성 시 Comparator 옵션을 통해 오름차순, 내림차순을 지정할 수 있다.
`TreeSet<Integer> set = new TreeSet<>(Comparator.reverseOrder())`

### LinkedHashSet
> 입력된 데이터들이 **순서**대로 저장되는 Set 인터페이스의 구현체

### PriorityQueue
> Comparator에 의해 정렬된 순서대로 poll() 되는 Queue

### 다익스트라 알고리즘
> 다이나믹 프로그래밍을 활용한 최소 경로 탐색 알고리즘

```java
while (queue.size() > 0) {
	Road poll = queue.poll();
	int pollCity = poll.city;
	int pollCost = poll.cost;

	if (arr[pollCity] < pollCost) {
		continue;
	}
	for (Road road : list.get(pollCity)) {
		if (arr[road.city] > pollCost + road.cost) {
			arr[road.city] = pollCost + road.cost;
			queue.add(new Road(road.city, pollCost + road.cost));
		}
	}
}

```
* 코드가 이해가 안될 때는 코드에 대고 직접 값을 표시하면서 생각해보는게 도움이 많이되었다
<img src="https://user-images.githubusercontent.com/92678400/181067829-3befff1d-e3a6-41e6-9da4-9b3755f5662f.png" width="600px" />

</details> 

<details><summary>7월 27일(수)</summary><br>

## 예외처리
> 요약 :  예외 처리는 @ExceptionHandler + @ControllerAdvice 조합으로 깔끔하게!

기본적으로 예외가 catch 되지 않고 서블릿까지 던져지면 브라우저에서는 500 에러로 표시된다

* 요청 
`WAS -> 필터 -> 서블릿 -> 인터셉터 -> 컨트롤러`
* 컨트롤러에서 에러 발생
`WAS <- 필터 <- 서블릿 <- 인터셉터 <- 컨트롤러(에러)`
* 오류 페이지 다시 호출
`WAS -> 서블릿 -> 컨트롤러 `
	* 여기서 필터와 인터셉터는 에러페이지 요청 시에는 호출되지 않도록 함
		* 필터 : `dispatchType = REQUEST`에 대해서만 호출되도록 함
		* 인터셉터 : `excludePatterns()`를 통해 에러페이지 호출 URI 제외시킴

### BasicErrorController
> 예외에 대해서 적절한 html 화면을 제공할 때 사용되는 컨트롤러

스프링 부트에서 제공하는 기능으로, `WebServerCustomizer`를 직접 만들고 ErrorPage를 추가하는 작업을 안해도 된다

**Error page 선택 우선 순위**
1. `resources/templates/error/에러코드.html`
2. `resources/static/error/에러코드.html`
3. `resources/templates/error.html`

* 여기서 html파일은 `404`처럼 에러코드를 구체적으로 명시하거나 `4xx` 형식으로 만들면 된다(`4xx`는 모든 400번대 에러에 대해서 해당 error 페이지가 사용된다는 뜻)

* 1,2에 조건에 맞는 파일이 없으면 default로 3번 파일이 호출된다

* 에러 표기 시에 어떤 정보들을 포함할지 `application.properties` 파일을 통해 설정할 수 있다
```
server.error.include-exception=true
server.error.include-message=on_param
server.error.include-stacktrace=on_param
server.error.include-binding-errors=on_param
```
 
### ExceptionResolver
> 핸들러에서 발생하는 예외를 바로 WAS로 바로 보내지 않고 중간에 잡아서 처리해줄 수 있게 해준다 (만약 처리하지 않고 그대로 WAS까지 예외가 던져지면 **500** 에러 발생)

<img src="https://user-images.githubusercontent.com/92678400/181257246-73e38491-3b6f-4df0-8fcb-a03e12a87234.png" width="800px"/>  

출처: 김영한님의 스프링 MVC2 강의  

수동으로 예외들을 잡으려면 `HandlerExceptionResolver`를 구현하는 클래스를 생성하고, `resolveException()` 메서드를 오버라이딩하여 아래와 같이 구현할 수 있다  
```java
if (ex instanceof IllegalArgumentException) {
	response.sendError(HttpServletResponse.SC_BAD_REQUEST, ex.getMessage());
	return new ModelAndView();
}
```


하지만 스프링에서 자동으로 등록해주는 `ExceptionResolver`들을 쓰면 훨씬 편하다!  다음 순서대로 우선적으로 호출된다
1. ExceptionHandlerExceptionResolver : 예외 발생 시 `@ExceptionHandler`이 붙어있는 메서드를 호출한다(**메서드 인자에 있는 예외 타입과 매치**가 되면 해당 메서드가 호출된다)
```java
@ExceptionHandler
public ResponseEntity<ErrorResult> userExHandler(UserException e) {
	ErrorResult errorResult = new ErrorResult("USER-EX", e.getMessage());
	return new ResponseEntity(errorResult, HttpStatus.BAD_REQUEST);
}
```

2. ResponseStatusExceptionResolver : `@ResponseStatus` 어노테이션을 찾아서 `response.sendError()`를 호출하여 에러코드를 바꿔준다
3. DefaultHandlerExceptionResolver : 스프링 내부 오류를 처리해준다 (ex: 파라미터 타입이 맞지 않는 경우 발생하는 `TypeMismatchException`)

> @ExceptionHandler를 사용하면 HandlerExceptionResolver 인터페이스를 구현하지 않고도 편리하게 에러를 처리할 수 있다.  
하지만, 해당 로직을 예외를 처리할 컨트롤러 안에 작성해야하기 때문에 코드가 지저분해지기도하고, 각각의 컨트롤러에 대해 @ExceptionHandler를 적용한 메서드를 만들어줘야한다.  
이러한 불편함을 없애기 위해 사용하는 것이 `@ControllerAdvice`!

### @ControllerAdvice
> 지정된 컨트롤러들에서 발생한 예외들을 다 잡아준다. 각각의 예외에 대한 처리는 @ExceptionHandler를 사용한다

* `@RestControllerAdvice`는 @ControllerAdvice + @ResponseBody 와 같다

```java
@RestControllerAdvice
public class ExControllerAdvice {

@ResponseStatus(HttpStatus.BAD_REQUEST)
@ExceptionHandler 
public ResponseEntity<ErrorResult> userExHandler(UserException e) {
	ErrorResult errorResult = new ErrorResult("USER-EX", e.getMessage());
	return new ResponseEntity(errorResult, HttpStatus.BAD_REQUEST);
}

@ResponseStatus(HttpStatus.FORBIDDEN)
@ExceptionHandler 
public method2(XXException e){..}
...
}
```

#### Controller 범위 지정
> 예외를 잡을 Controller의 범위를 지정할 수 있다  
> 범위를 생략하면 모든 Controller의 예외를 잡는다

* `@ControllerAdvice(assignableTypes = {ControllerA.class, ControllerB.class})`
특정 Controller들만 지정

* `@ControllerAdvice("com.example.teapot")`
특정 패키지 내의 Controller들을 지정

</details> 

<details><summary>7월 28일(목) - Spring MVC 2편 끝</summary><br>

> MVC 2편의 뒷 부분(타입 컨버터, 파일 업로드) 부분은 써본 적이 없는 기술이라 와닿지 않아서 패스하였다
---

### Array to List
> Array를 List로 변환
```java
List<Integer> list = new ArrayList<>(Arrays.asList(arr))
```

### List to Array
> List 를 Array로 변환

```java
Integer[] arr = list.toArray(new Integer[0]);
```

* `new Integer[0]` 을 해주는 이유는 [Baeldung](https://www.baeldung.com/convert-array-to-list-and-list-to-array)과 [여기](https://shipilev.net/blog/2016/arrays-wisdom-ancients/#_conclusion)(두 번째 링크는 너무 길어서 못 읽어보았다)

### Comparator, Collections.sort()
> 특정 값을 기준으로 정렬하기를 원할 때, `Comparator`를 구현하는 클래스를 만들어 `compareTo()`를 오버라이딩 해도 되지만, 람다식을 이용해 더 간단하게 구현할 수 있다

```java
Collections.sort(list, (o1, o2) -> {
	return o1.cost - o2.cost;
});
```

</details> 

<details><summary>7월 29일(금) - <a href="https://www.inflearn.com/course/%EC%9E%90%EB%B0%94-%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98-%EB%AC%B8%EC%A0%9C%ED%92%80%EC%9D%B4-%EC%BD%94%ED%85%8C%EB%8C%80%EB%B9%84#">인프런 알고리즘 강의</a> 끝</summary><br>

**알고리즘 문제 문자열 파트를 풀면서 배운 소소한 팁들**

##### `Character.isLowerCase()`
> Character이 소문자인지 확인할 수 있다. 
> `isUpperCase()` 도 있다

##### `StringBuilder(string).reverse()` 또는 `sb.reverse()`
> StringBuilder 안에 저장된 문자열을 뒤집을 수 있다

##### `string.replaceAll(“[^A-Z]”, “”)`
> 정규 표현식을 이용해 대문자 알파벳(`A-Z`)이 아닌(`^`) 것은 다 빈문자열로 바꾼다

##### `Integer.parseInt(string, 2)`
> 2진수인 string을 10진수로 변환한다

##### `Integer.parseInt(“000302”)`
> 앞에 `0`들을 뗀 자연수 `302`로 만들어준다

</details> 

<details><summary>...</summary><br>


</details> 