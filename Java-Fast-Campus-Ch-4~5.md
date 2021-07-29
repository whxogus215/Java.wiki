## 2021-07-28 (3-16(2)~4-1)
* Object 클래스 : 모든 자바 클래스의 최상위 클래스 = 모든 클래스는 Object 클래스의 상속을 받는다.(Object 메서드를(final로 선언된 메서드를 제외하고)재정의할 수 있다.)
* 모든 클래스는 Object 의 상속을 받는데 이 때 컴파일러가 자동으로 extends 함.
* Object 클래스는 자바 lang 패키지에 들어있으며 마찬가지로 컴파일러가 자동으로 import 함.
* toString() : 객체의 정보를 String으로 바꿔서 출력
> int 나 String 클래스는 이미 재정의가 되어 있음. -> 이 클래스의 변수를 출력할 때는 자동으로 toString이 실행됨 ( 따라서 주소 값이 나오지 않음 )
> 다른 클래스에서 toString을 사용할 때는 재정의하는 경우가 많음 ( 값을 출력하고 싶을 때 )

## 2021-07-29 (4-2)
* Object 클래스의 equals 메서드를 통해 물리적으로는 다른 메모리에 위치하지만 논리적으로 같은 인스턴스임을 확인할 수 있다.
> 즉, 주소는 다르지만(메모리 위치가 다르기 때문) 인스턴스가 갖고 있는 정보가 동일하기 때문에 같은 인스턴스라고 보는 것(논리적 일치, 물리적 불일치)
* hashCode 메서드는 인스턴스의 주소를 반환한다.
* 두 인스턴스가 갖기 위한 조건 : equals - True 반환, hashCode - 같은 값 반환 -> 즉, 두 메서드를 재정의하여 이와 같은 조건을 만들어야함\
  (물리적으로 다른 주소 값을 가지지만 메서드를 재정의하여 임의적으로 갖게 만들어주는 것임!)
* clone 메서드를 통해 객체의 원본을 복제할 수 있음 (단, Cloneable 인터페이스를 구현한다고 명시해야됨!)
* toString() = System.out.println(인스턴스) : 객체의 정보를 String으로 출력 (재정의 하였을 때, Integer/String 클래스 제외)

## 2021-07-30 (4-3~4)
* String의 선언 방식에 따라 주소 위치가 다름 (즉, 두 개는 다른 인스턴스임) : new String - 힙 메모리, "abc" - 상수 풀에 있는 주소를 참조
> String str1 = "abc" : 상수 풀에 위치한 abc라는 문자열을 가리키는 주소 값을 str1이 가지고 있다는 뜻!
* 한 번 생성된 String은 불변(Immutable)이므로(final로 선언됨), 두 개의 문자열을 연결할 때(concat 메서드)는 기존의 문자열이 그대로 존재함 (메모리 낭비 우려)
> 따라서 StringBuilder나 StringBuffer를 사용함.
* StringBuilder 및 StringBuffer는 내부적으로 가변적 char[] 멤버변수를 갖고 있음 (문자열을 변경하거나 연결할 때 유용) -> toString으로 String 반환
> 인스턴스를 변경하지 않고 내부 char[]를 변경하기 때문
* **StringBuffer나 StringBuilder는 String 클래스가 아니기 때문에 따로 String 클래스의 변수에 toString 메서드로 String 값을 반환하여 출력해야함!**






