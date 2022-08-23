> 매일 어떤 공부를 하고 있는지 기록한다

## [7월 TIL](https://github.com/honeySleepr/TIL/wiki/7%EC%9B%94-TIL)

<br>
<details><summary>8월 1일(월)</summary><br>

**필터**
* 서블릿 단에서 실행된다
* 디스패처 서블릿으로 요청이 전달되기 전, 후에 필요한 부가작업을 처리해준다(`dofilter()`)
* 스프링과 무관하게, 웹에서 전역적으로 처리해야하는 작업들은 필터에서 처리한다

**인터셉터**
* 스프링 컨테이너 단에서 실행된다
* 디스패처 서블릿이 컨트롤러를 호출하기 전(`preHandler()`), 후(`postHandler()`,`afterCompletion()`)에 필요한 부가작업을 처리해준다

그러므로 특정 url로 요청이 왔을 때 단순히 redirect 시키는 요청의 경우 굳이 디스패처 서블릿을 건너 스프링 컨테이너 단까지 넘어올 필요 없이 서블릿 단의 필터 선에서 해결하는 것이 효율적인 방법이 맞는 것 같다(@riako 짱)

![image](https://user-images.githubusercontent.com/92678400/182168431-5b634605-e64a-46c0-aeca-630f8972a50b.png)  
[[이미지 출처]](https://mangkyu.tistory.com/173)

### Regex 정규표현식
> 미루고 미뤄왔던 정규표현식을 배웠다. 한번 배워뒀으니 앞으로 요긴하게 사용할 것 같다

[YouTube](https://www.youtube.com/watch?v=t3M6toIflyQ)
[RegexOne - Learn Regular Expressions](https://regexone.com/)

* `?:`
해당 괄호를 그룹으로 저장하지 않겠다는 뜻
`(\w+)` 이러면 문자열이 그룹으로 저장되지만
`(?:\w+)` 이러면 저장되지 않는다 

* `\b`: 단어의 시작, 끝을 의미한다
문장의 시작과 끝을 의미하는 `^`과 `$` 와 비슷한 맥락에서 사용하면 된다
 * `\w` : 문자와 숫자를 뜻한다 
 * `\d` : 숫자를 뜻한다 
* `\s` : 빈 문자열
* `[abc]`, `[a-z]` : a,b,c 중에 하나, 또는 a~z 중에 하나의 문자를 뜻한다
	* `[^abc]` : `^`는 부정의 의미. a,b,c가 아닌것을 뜻한다
	* [a-zA-Z] : 소문자 또는 대문자 하나를 뜻한다
* `.` : 모든 문자(단어,숫자,특수기호, 공백 등등)

* `+` : 위의 기호들 뒤에 붙이면, 해당 문자 1개 또는 그 이상을 뜻한다
* `*` : 해당 문자 0개 또는 그 이상을 뜻한다
* `?` : 해당 문자가 optional 하다는 뜻이다
* `{n,m}` : 해당 문자 최소 n개, 최대 m개를 뜻한다. m은 생략할 수 있다  

</details> 

<details><summary>8월 2일(화)</summary><br>

## @ConfigurationProperties

 <img src="https://user-images.githubusercontent.com/92678400/182438892-6f456ea8-583f-4ab5-bd72-e385317189cc.png" width="900px" />


### 에라토스테네스의 체
> 소수를 구하는 방법

```java
for (int i = 2; i * i <= N; i++) { 
    if (arr[i] == 0) { /* 소수 인 경우 0, 소수가 아닌 경우 1*/
        for (int k = i * i; k <= N; k += i) {
            arr[k] = 1;
        }
    }
}
```

* 만약 소수 리스트가 아니라, 단순하게 특정 숫자가 소수인지를 판별하는 경우라면 굳이 2중 for문을 돌 필요가 없다
```java
private boolean isPrime(int num) {
    for (int i = 2; i * i <= num; i++) {
        if (num % i == 0) {
            return false;
        }
    }
    return true;
}
```

</details> 

<details><summary>8월 3일(수)</summary><br>

### toMap()
> Collection을 **Map**으로 변환해준다  
`list.stream().collect(Collectors.toMap(~))..`
```java
List<Integer> list = new ArrayList<>(List.of(5, 2, 3, 4, 5));

Map<Integer, Integer> collect1 = list.stream()
    .collect(Collectors.toMap(i -> i, i -> i * 100));
// 키 중복(=5)이 있어서 IllegalStateException!

Map<Integer, Integer> collect2 = list.stream()
    .collect(Collectors.toMap(i -> i, i -> i * 100, (v1, v2) -> v1 * 100 + v2));
// [2=200, 3=300, 4=400, 5=50500]

Map<Integer, Integer> collect3 = list.stream()
    .collect(Collectors.toMap(i -> i, i -> i * 100, (v1, v2) -> v1 * 100 + v2, LinkedHashMap::new));
// [5=50500, 2=200, 3=300, 4=400]
```
**toMap() 의 인자는 최소 2개, 최대 4개이다**  
* toMap(1,2)  
* toMap(1,2,3)  
* toMap(1,2,3,4)  
  

1. **Key를 결정하는 Function**
list의 요소를 인자로 사용하여 반환값을 결정한다. 
	* `i -> i` 형태로 그대로 자기 자신을 출력해도 되고 (Function.identity()도 이와 같은 역할을 한다)  
	* `i -> i.getname()` 형태로도 쓸 수 있고 
	* `i -> Boolean.TRUE` 처럼 입력 인자와 상관 없는 값을 반환해도 된다
	* 
2. **Value 를 결정하는 Function**
1번과 마찬가지로 입력 인자를 받아 반환값을 지정해주면 된다

3. **만약 Key 중복이 일어날 경우 처리하는 BinaryOperator**
BinaryOperator는 BiFunction의 하위타입 인터페이스이다  
즉, 입력값 두 개를 넣고 반환값 하나를 받는 function인 것이다
	*  `(a,b) -> a` : key A에 대해 value가 a(원래 있던 값), b(나중에 들어온 값) 두개가 입력되어 중복이 발생했을 때 어떻게 처리할지를 정의해주면 된다  
	이 경우엔 이후 값은 안 쓰고 기존 값을 그대로 value로 유지하겠다는 것

4. **반환할 Map 구현체를 정의하는 Supplier**
네번째 인자를 생략할 경우 default로 **HashMap**이 생성된다  
	* 예를 들어 입력 순서를 유지하고 싶다면 `LinkedHashMap::new` 형태로 사용할 수 있다

<img src="https://user-images.githubusercontent.com/92678400/182685100-17116460-29c8-47ea-8a47-097eaf4af3d6.png" width= "700px" />

</details> 

<details><summary>8월 4일(목)</summary><br>

### ArgumentResolver 적용 방법

![image](https://user-images.githubusercontent.com/92678400/182920514-92863fb4-8b10-4a74-b149-f128a14ecad8.png)
![image](https://user-images.githubusercontent.com/92678400/182921409-f6618425-a8ba-4e8d-8cf3-265e2193a871.png)
<br><br>
### Interceptor 적용 방법

![image](https://user-images.githubusercontent.com/92678400/182921536-7f30ec4f-3eab-411d-9601-4a9a1938b442.png)

<br><br>
### Filter 적용 방법

![image](https://user-images.githubusercontent.com/92678400/182921586-130b6559-df39-4e66-9803-d90f7bec2c6d.png)
<br><br>
> 위 세가지 모두 `WebMvcConfigurer`를 구현한 Configuration 클래스에서 아래와 같이 등록한다

![image](https://user-images.githubusercontent.com/92678400/182921348-e9072fa0-737f-4f37-9f4d-5e55eae8851c.png)

> 셋의 호출 순서는 1.Filter, 2.Interceptor, 3.ArgumentResolver 이다

</details> 
<br>
<details><summary>8월 8일(월)</summary><br>

## 비트 연산
### `|` (OR) 연산
> 두 수를 이진수로 변환하여 비교했을 때, 같은 자리의 수가 하나라도 1이면 1, 둘 다 0 이면 0으로 변환한다 [비밀지도](https://school.programmers.co.kr/learn/courses/30/lessons/17681) 같은 문제에서 사용할 수 있다
```java
int a = 9;
int b = 30;
System.out.println(Integer.toBinaryString(a));
System.out.println(Integer.toBinaryString(b));
System.out.println(Integer.toBinaryString(a|b));

//출력:
1001
11110
11111
```

### `&` (AND) 연산
> 같은 자리의 숫자가 둘 다 1인 경우에만 1, 그외에는 0으로 변환한다
* `1001 & 11110`  -> 1000
* `^` (XOR) 연산은 이와 반대로 두 수의 각 자리수가 다른 경우에만 1로 변환한다

### `~` (NOT) 연산
> 각 자리 수를 반대로 변환한다
* `~1001` -> 0110

### `>>`,`<<` (Shift) 연산
> 이진수를 화살표 방향에 따라 오른쪽 또는 왼쪽으로 지정된 수 만큼 민다
* `16<<1` : 10000 -> 100000 = 32
* `16>>3` : 10000 -> 10 =  2


</details> 

<details><summary>8월 9일(화)</summary><br>

## JPA Entity 클래스와 기본 생성자
### 왜 기본 생성자가 필요한가?
> JPA는 동적으로 객체를 생성하기 위해 Reflection API를 사용한다  
> Reflection API는 객체의 기본생성자를 이용해 객체를 생성한다  
> 즉, 기본 생성자가 없으면 Reflection API를 통해 객체를 생성하는 것이 불가능하고, 객체의 필드에 값을 매핑 하는 것 역시 불가능해지기 때문이다.

* 하이버네이트 같은 구현체들은 바이트코드 조작 라이브러리 등을 이용해 Reflection을 사용하지 않고 우회해서 이 문제를 해결하기도 하는데, 완벽한 해결책도 아닐 뿐더러 상황에 따라 될때도 안될때도 있다. [김영한님 답변](https://www.inflearn.com/questions/105043)
* JPA 스펙에서 **기본생성자는 필수**로 강제해두었기 때문에 지키도록 하자

### 왜 private 접근제어자는 안되나
> JPA에서 지연로딩을 사용할 때 만들어지는 **proxy 객체**는 해당 Entity 클래스를 **상속**한다. 그런데 상위 클래스인 Entity 클래스의 기본생성자가 **private**이면 상속이 불가능하기 때문이다!

---

## stream.collect() (인자 3개)
> ArrayList와 같은 컨테이너(?)를 stream 내부에서 생성하여 바로 요소들을 집어넣을 수 있는 최종 연산

![04FF2AF2-1E31-4BFC-A1AC-F40308C42583](https://user-images.githubusercontent.com/92678400/183708956-e4ac0045-4cae-4848-bc3a-59da9ed5592f.png)

```java
String string = s.chars()
    .boxed()
    .sorted(Comparator.reverseOrder())
    .collect(StringBuilder::new, StringBuilder::appendCodePoint, StringBuilder::append)
    .toString();
```
	* **Supplier 인자** : StringBuilder를 생성한다  
	* **첫번째 BiConsumer 인자** : Supplier에서 만든 컨테이너와 stream의 요소를 입력받아 어떻게 처리할지 정의한다  
	저걸 풀어 쓰면 `(sb, integer) -> sb.append(integer)` 와 같다  
	* **두번째 BiConsumer 인자** :  이전 BiConsumer에서 만들어진 결과들을 어떻게 합칠지 정의한다. `(sb, sb2) -> sb.append(sb2)` 와 같다  

> 만약 StringBuilder 대신 예를 들어 ArrayList를 쓴다면 
> `ArrayList::new`, `ArrayList::add`, `ArrayList::addAll` 가 된다

</details> 

<details><summary>8월 10일(수)</summary><br>

## revert
> 기존 커밋을 취소하는 커밋을 만든다  
> **reset 과 달리 revert 커밋이 생기지만 기존 커밋 히스토리를 건드리지 않는다**  

* `git revert HEAD~2`  
현재 `HEAD`에서 전전 커밋을 취소하는 커밋을 만든다. Commit Hash를 명시해도 된다

* `git revert HEAD~2..`   
`HEAD~2` 커밋 **이후로** 생긴 커밋들을 각각 revert 하는 커밋을 만든다  
![52C1EA2F-5040-463B-B9E1-D51CCE069F82](https://user-images.githubusercontent.com/92678400/183808280-d034b2e5-6fd1-4b9b-896c-b484b050acd0.png)  

  * test3 = HEAD 상태에서 `git revert HEAD~2..` 을 하면 test1은 revert에 포함되지 않는다


* `git revert HEAD~3..HEAD~1`  
`HEAD~3` 다음 커밋 부터 `HEAD~1` 까지의 커밋을 revert 한다
![6D28D3AA-AEF4-4717-A18B-A014F9A81288](https://user-images.githubusercontent.com/92678400/183808294-2518f5ed-abb3-43c4-9beb-8277923dd222.png)
  * test3 = HEAD 상태에서 `git revert HEAD~3..HEAD~1` 을 하면 test1, test2 커밋만 revert 된다

* `git revert -n HEAD~3`  
`-n` 옵션을 붙여줌으로써 **하나의 revert 커밋으로 여러개의 커밋을 revert 시킨다**  
 단, 위 명령어 입력 후 git commit을 해줘야 revert 커밋이 만들어진다
![820EDB45-C231-40F6-B191-4BBB7963D441](https://user-images.githubusercontent.com/92678400/183808308-fe0e8737-f7c1-4078-b266-e51118eef78c.png)

</details> 

<details><summary>8월 11일(목)</summary><br>

## hashCode()와 equals()
> 두 인스턴스가 같은 값(상태)를 가지고 있을 경우 같은 인스턴스로 인식되어야 하는 경우에 오버라이딩 하는 메서드들
> VO(값 객체)에서만 사용하는 것이 권장된다

### 두 객체를 비교하는 과정
1. 우선 `hashCode()` 를 통해 **hash**값이 일치하는지 확인한다  
	* 해쉬값이 **다르면** 무조건 다른 객체로 판단된다
	* 해쉬값이 **같으면** equals()를 통해 추가적인 판별을 하게된다
		* 즉 **hash값이 다르면 무조건 서로 다른 객체로 판별되고, hash값이 같으면 다를 수도 있고 같을 수도 있다**
2. 1에서 hash값이 달랐다면, `equals()`에서 정의된 로직에 따라 일치 여부를 추가적으로 판별하게된다.   
3. **hashcode()와 equals()의 결과가 모두 일치해야 같은 객체로 판별된다**  

> hashcode를 오버라이딩 해주지 않으면 우리가 같은 객체라고 판단하는 객체들이라도 서로 해쉬값이 다르게 된다. 
예를 들어 아래와 같은 클래스가 있을 때  
```java
class Point{
    private int a;
    private int b;
}
```  
우리는 `Point p1 = Point(1,1)` 와  `Point p2 = Point(1,1)` 는 상태(a,b)가 같기 때문에 서로  같다고 판단되기를 원한다고 하자

### hashCode()를 오버라이딩 해주지 않으면?
**객체의 주소값 만으로 해쉬를 만든다**. 그렇기 때문에 객체의 상태(a,b)가 같더라도 해쉬값은 서로 다르게 된다. 그러면 HashSet에 넣게될 경우에 중복으로 걸러지지 않으며, 
p1과 p2를 HashMap의 Key로 써도 같은 Key로 인식되지 않는다.
즉, 위에 1단계에서 서로 다른 객체로 판별되어 equals() 까지 도달하지도 못한다

### equals()를 오버라이딩 해주지 않으면?
**객체의 주소값으로만 비교한다** (`p1 == p2`). 그래서 hashCode()를 오버라이딩 하여 상태(a,b)가 같은 두 객체 p1, p2의 해쉬값이 같아졌더라도, equals() 검증 단계에서는 두 주소값이 달라 서로 다른 객체로 판별되어버린다. 우리가 원하는건 그게 아니기 때문에 equals()에서 상태(a,b)가 같으면 true를 반환하도록 오버라이딩 해야한다

> 각 메서드의 오버라이딩은 IntelliJ의 오버라이딩 기능(단축키(Mac) : Control + O)을 사용하면 쉽게 할 수 있다

</details> 

<details><summary>8월 12일(금)</summary><br>

## JPA batch insert
> ID 생성 전략을 **IDENTITY**로 사용할 경우 Hibernate가 batch insert를 아예 막아버리기 때문에 JPA를 이용해서는 batch insert가 불가능하다. 

* 그 대안으로 **Spring Data JDBC**의 `batchUpdate()`를 활용할 수 있다 
	* [Spring Data에서 Batch Insert 최적화](https://homoefficio.github.io/2020/01/25/Spring-Data%EC%97%90%EC%84%9C-Batch-Insert-%EC%B5%9C%EC%A0%81%ED%99%94/)
	* [JdbcTemplate을 사용하여 batch insert 기능 구현](https://wave1994.tistory.com/160)

> JDBC 다 까먹었다. 나중에 Batch Insert가 필요할 때 공부해봐야겠다

## `cascade` 와 `orphanRemoval`
> **cascade 설정을 REMOVE**로 해두는 것과 **orphanRemoval 옵션을 true**로 해두는 것의 차이점은?
* **부모 엔티티 삭제** 시에는 둘다 같은 역할을 한다. 부모 삭제 시 그와 연관된 자식 엔티티들도 삭제된다
* 부모 엔티티는 놔두고 **자식 엔티티만 제거** 한 경우에는 차이가 있다.  
	* `CascadeType.REMOVE`를 해놓은 경우 flush를 해도 **자식 엔티티가 삭제되지 않는다**(연관관계만 끊어진 것 뿐)  
	* `orphanRemoval=true`를 해놓으면 flush 시에 연관관계가 끊긴 **자식 엔티티는 삭제된다**

> 그렇기 때문에 부모 엔티티에서 자식 엔티티의 생명 주기를 완전히 관리하고자 한다면  
`cascade = CascadeType.REMOVE`와 `orphanRemoval = true` 옵션을 둘다 붙여주면 되는 것이다

</details> 
<br>
<details><summary>8월 15일(월)</summary><br>

* **오브젝트**

#### 낮은 결합도, 높은 응집도!

**응집도**란 변경이 발생할 때 모듈(패키지, 클래스) 내부에서 발생하는 변경의 정도.   
하나의 변경을 수용하기 위해 모듈 전체가 함꼐 변경된다면 **응집도가 높은 것**이고, 모듈의 일부만 변경된다면 **응집도가 낮은 것**이다.  
또한 하나의 변경에 대해 하나의 모듈만 변경된다면 응집도가 높지만, 다수의 모듈이 함께 변경돼야 한다면 응집도가 낮은 것이다

**결합도**는 한 모듈이 변경되기 위해서 다른 모듈의 변경을 요구하는 정도.   
즉, 하나의 모듈을 수정할 때 얼마나 많은 모듈을 함께 수정해야 하는지!

**클래스 응집도 판단하기**
1. 클래스가 하나 이상의 이유로 변경된다?  
2. 클래스의 인스턴스 변수를 초기화하는 시점이 다르다?  
3. 메서드들이 어떤 인스턴스 변수를 사용하는지로 나뉠 수 있다?    
-> 이러면 **응집도가 낮으니 개선이 필요하다**는 신호이다!

> 메시지가 객체를 선택하도록 책임 주도 설계 방식을 따르면 캡슐화와 낮은 결합도를 손쉽게 달성할 수 있다

</details> 

<details><summary>8월 16일(화)</summary><br>

### 인터페이스

```java
public interface PracticeInterface {
	String NAME = "BC"; /* `public static final`이 자동으로 붙는다 */

	/**
	 * <h2>구현 클래스에서 `public 메서드`로 구현해야하는 메서드</h2>
	 */
	void abstractMethods();

	/**<h2>
	 * 인터페이스 내에서 구현할 수 있는 메서드. public 접근제어자가 자동으로 붙는다.<br>
	 * 구현 클래스에서 오버라이딩도 가능하다.</h2>
	 */
	default void defaultMethods(){
		System.out.println("default methods");
		privateMethods();
	}
	/**<h2>
	 * 인터페이스 내에서만 구현 및 사용 가능한 private 메서드<br>
	 * 오버라이딩 불가 (자바9에서 추가된 기능)</h2>
	 */
	private void privateMethods(){
		System.out.println(">>>>private methods");
	}

	/**
	 * <h2>
	 * 인터페이스 내에서 구현되어야하는 public static 메서드<br> 오버라이딩 불가 </h2>
	 */
	static void staticMethods(){ /*  */
		System.out.println("static methods");
	}


}

```

</details> 

<details><summary>8월 17일(수)</summary><br>

> **JPA**

## QueryDsl 의존성
> 김영한님의 강의에 나왔던 plugin 을 사용하는 방식은 더이상 Gradle에서 업데이트 되고 있지 않아서 Annotation Processor를 사용하는 의존성을 사용하는게 권장된다고 한다  [링크](http://honeymon.io/tech/2020/07/09/gradle-annotation-processor-with-querydsl.html)

* build.gradle
```
dependencies {
...
// Querydsl
implementation 'com.querydsl:querydsl-jpa'
annotationProcessor "com.querydsl:querydsl-apt:${dependencyManagement.importedProperties['querydsl.version']}:jpa"
annotationProcessor "jakarta.annotation:jakarta.annotation-api"
annotationProcessor "jakarta.persistence:jakarta.persistence-api"
}
```

* 기존 build.gradle에 있던 querydsl과 관련된 모든 설정을 걷어내고 `dependencies` 안에 위 네줄만 넣어주면 OK!

## @Convert
> `DB <-> Entity` 전환 시 필드 데이터를 변환해준다
> [우아한형제들 기술블로그](https://techblog.woowahan.com/2600/)

1. `DB <-> Entity` 변환이 필요한 엔티티의 필드에 `@Convert`를 붙여준다
` @Convert(converter = MyConverter.class)`

2. `AttributeConverter<ENUM, STRING>` 를 구현하는 MyConverter 클래스를 생성하고, 클래스에 `@Converter`를 붙여준다

3. 메서드들을 오버라이딩 하여 변환할 값을 리턴하도록 한다
```java
@Converter
public class MyConverter implements AttributeConverter<MyEnum, String> {

	@Override // DB에 넣을 때는 String 으로 넣고
	public String convertToDatabaseColumn(MyEnum myEnum){
		return myEnum.get원하는값()
	}

	@Override // DB에서 Entity로 꺼낼때는 Enum으로 변환한다
	public MyEnum convertToEntityAttribute(String code){
		return MyEnum.코드값으로_ENUM_찾는_메서드(code)
	}
}
```

* Converter 클래스가 많아질 경우 `AbstractLegacyEnumAttributeConverter`를 구현하는 방식을 사용할 수도 있다(위에 우형블로그 링크 참조)

</details> 

<details><summary>8월 18일(목)</summary><br>

## QuickSort

* **전체 흐름**  

 <img src="https://user-images.githubusercontent.com/92678400/185291366-372debde-a58d-4d9b-93c0-afe4a251a435.png" width="500px" />

* **partition 작업**  

 <img src="https://user-images.githubusercontent.com/92678400/185291375-6c247070-a120-402d-9910-e0421e40e11f.png" width="500px" />

* **Java 코드**
<details><summary><b>펼치기</b></summary><br>

```java
public static void main(String[] args) throws IOException {
	  ...
    quickSort(arr, 0, arr.length - 1);
	  ...
}

private static void quickSort(int[] arr, int start, int end) {
    int part2 = partition(arr, start, end); /* 오른쪽 파티션의 시작 인덱스를 구한다 */

    /* part2 시작 위치와 start 간의 차이가 1이면 왼쪽 파티션의 크기는 1인 것이다. 이 경우에는 왼쪽 파티션은 더이상 작업을 할 필요가 없다.
    그러므로 이 경우를 제외하고 재귀를 돌린다 */
    if (part2 - start > 1) {
        quickSort(arr, start, part2 - 1);
    }
    if (end - part2 > 0) {
        quickSort(arr, part2, end);
    }
}

/**
 * <h2>파티션2의 시작 인덱스를 구한다</h2>
 */
private static int partition(int[] arr, int start, int end) {
    int mid = arr[(start + end) / 2]; /* while문 안에서 mid 인덱스의 값이 바뀔 수 있기 때문에 while문 밖에서 값을 저장해둔다 */
    while (start <= end) {
        while (arr[start] < mid) {
            start++;
        }
        while (arr[end] > mid) {
            end--;
        }
        /* 여기서 조건을 안 걸어주면 arr[mid] 값이 swap 된 경우 정렬이 꼬일 수 있다 */
        if (start <= end) {
            int temp = arr[start];
            arr[start] = arr[end];
            arr[end] = temp;
            start++;
            end--;
        }
    }
    return start;
}
```
</details>

---

</details> 

<br>
<details><summary>8월 22일(월)</summary><br>

## MergeSort
> 시간 복잡도: 평균, 최악 모두 **O(nlogn)**  
> 실행 시 별도의 저장공간(temp[])을 필요로 한다

* **전체 흐름**
<img src="https://user-images.githubusercontent.com/92678400/185971938-3a6fd3c0-142c-42b2-aecf-5f7adffcd908.png" width=500px>

* **Java 코드**
<details><summary><b>펼치기</b></summary><br>

```java
public static void main(String[] args) throws IOException {
	  ...
    mergeSort(arr, temp, 0, arr.length - 1);
	  ...
}

private static void mergeSort(int[] arr, int[] temp, int start, int end) {
    if (start < end) { /* start == end 되면 재귀 return! */
        int mid = (start + end) / 2;
        mergeSort(arr, temp, start, mid);
        mergeSort(arr, temp, mid + 1, end);
        merge(arr, temp, start, mid, end);
    }
}

private static void merge(int[] arr, int[] temp, int start, int mid, int end) {
    for (int i = start; i <= end; i++) {
        temp[i] = arr[i];
    }
    int part1 = start;
    int part2 = mid + 1;
    int index = start;
    while (part1 <= mid && part2 <= end) {
        if (temp[part1] <= temp[part2]) {
            arr[index] = temp[part1];
            part1++;
        } else {
            arr[index] = temp[part2];
            part2++;
        }
        index++;
    }
    /* part1의 데이터가 남아있는 경우 그 값을 뒤에 붙여준다 */
    /* part2의 데이터가 남아있는 경우에는 이미 arr에 해당 값이 들어가있으므로 놔두면 된다 */
    for (int i = 0; i <= mid - part1; i++) {
        arr[index + i] = temp[part1 + i];
    }
}
```

</details>

</details> 

<details><summary>8월 23일(화)</summary><br>

## Auditing
> 스프링 Data JPA를 활용하여 엔티티 생성/수정 시간 등을 자동으로 저장해준다
> 등록자, 수정자 등의 정보도 자동으로 저장할 수 있다

1. 스프링 부트 Application 실행 클래스에 `@EnableJpaAuditing`을 추가한다

2. 엔티티를 생성하고 클래스에 다음 annotation 을 붙여준다  
 `@EntityListeners(AuditingEntityListener.class)`
	* 만약 공통 인자들을 묶어 상속하는 클래스로 사용할거라면 `@MappedSuperclass`도 붙여준다
	* 상속 클래스로 사용할 경우 직접 인스턴스를 생성할 일이 없으므로 **추상클래스**로 만들어준다

3. 적절한 필드에 @CreatedDate, @LastModifiedDate 등을 붙여준다
```java
@EntityListeners(AuditingEntityListener.class)
@MappedSuperclass
public abstract class BaseEntity {

@CreatedDate
@Column(updatable = false)
private LocalDateTime createdDate;

@LastModifiedDate
private LocalDateTime lastModifiedDate;
```

* @CreatedBy, @LastModifiedBy 를 사용하려면  **AuditorAware**를 사용해야한다
	
4. 필요한 클래스에서 상속받아 사용한다

> 참고: @Entity 클래스는 엔티티나 @MappedSuperclass로 지정한 클래스만 상속 가능하다

## @JoinColumn
> 외래키를 매핑할 때 사용한다. `다대일` 관계일때는 생략해도 된다

* name 옵션의 역할은 매핑할 외래키의 이름을 지정해줄 뿐, 외래키로 사용할 대상(One 쪽의 PK)을 변경하지는 않는다.
* `일대다` 단방향 관계일 때는 @JoinColumn을 꼭 사용해줘야한다. 그렇지 않으면 중간 테이블이 만들어진다. 하지만 애초에 **일대다 단방향 자체를 안쓰는게 좋다**!

</details> 

<details><summary>...</summary><br>

</details> 