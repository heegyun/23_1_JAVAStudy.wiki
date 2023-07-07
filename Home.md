# day01 
**1. 자바환경설정**
* [JDK 설치](https://www.oracle.com/java/technologies/downloads/)
* [InteliJ 설치](https://www.jetbrains.com/ko-kr/idea/download/)

**2. 따라해보기**
* "Hello World" 프로그램을 작성해 보자
* "GuGuDan"프로그램을 작성해 보자

**3. 자바프로그램 구조**
> _클래스명.java_

***
public class 클래스명 {

    /* 메소드 블록 */
    [public|private|protected] [static] (리턴자료형|void) 메소드명1(입력자료형 입력변수, ...) {
        명령문(statement);
        ...
    }

    /* 메소드 블록 */
    [public|private|protected] [static] (리턴자료형|void) 메소드명2(입력자료형 입력변수, ...) {
        명령문(statement);
        ...
    }
    ...
}

* 소스코드의 가장 바깥쪽 영역은 class 블록이다. 클래스명은 소스파일의 이름(클래스명.java)과 동일하게 사용해야 한다.

***

**4. 소스코드의 예**
```
 public class MyClass {   
  public static void main(String[] args) {   
    System.out.println("안녕, 자바");   
    }   
  }   
```

