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

### @ConfigurationProperties

 <img src="https://user-images.githubusercontent.com/92678400/182437226-45f792ba-a241-4d90-b5db-2b0b20fda362.png" width="900px" />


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

<details><summary>...</summary><br>


</details> 