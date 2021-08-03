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
* String 클래스 풀네임 : java.lang.String
> 클래스 풀네임 : java.lang."class name"
> 패키지 클래스 풀네임 : "패키지 이름.클래스 이름" ex. "ch04.Person"
* Class 클래스 : 컴파일 시 생성되는 class 파일을 가져오거나 동적 로드하는 메서드를 갖고 있다.
**> Class 클래스의 여러 메서드를 통해 클래스의 여러 생성자, 여러 메서드들을 반환받아서 정보를 알 수 있다!**
* 동적 로딩이란 컴파일 중에는 문자열 변수로 존재하고, 실제 실행(runtime)했을 때 변수에 원하는 클래스가 로딩되어 값이 부여되는(바인딩) 것을 말한다.
> Class.forName("클래스 이름") 메서드 사용
> 컴파일 시에는 클래스가 확정되지 않기 때문에 실행과정에서 오류가 생기면 프로그램에 큰 문제가 될 수 있음.
* Class 클래스를 사용하여 인스턴스 생성하는 경우 : reflection 프로그래밍_ 같은 로컬 메모리에 위치하지 않은, 객체의 타입을 알 수 없을 때 등등
> 로컬이 다르다는 뜻 : ex. 워드와 엑셀은 다른 프로그램으로 둘은 서로 다른 메모리를 사용함. 따라서 둘은 로컬이 다르다.

## 2021-07-31 (5-1)
* 자료구조(Data Structure)란 메모리에 존재하는 데이터들을 어떻게 관리할 것이냐에 대한 이론이다.
> 효율적인 자료구조가 곧 성능 좋은 알고리즘이 된다.
* _**선형 자료구조 : Array, LinkedList, Stack, Queue - 한줄로 자료를 관리 ( 앞 element와 뒤 element가 1대 1 관계)**_
* Array는 선언시 메모리 크기가 정해져있으므로, 데이터를 추가하거나 삭제할 때 요소의 개수에 따라 시간이 비례하여 소요된다.\
  데이터를 삭제하면 그 부분을 반드시 채워줘야 한다. (물리적 위치 = 논리적 위치) 따라서 데이터 수정에 시간이 걸림\
  하지만 element의 위치를 찾을 때는 Index 연산을 사용하므로 금방 찾을 수 있다.
* LinkedList는 자료의 물리적 위치와 논리적 위치가 다를 수 있으며, 앞 element는 뒤 element를 위한 Link를 가지고 있다.\
  따라서 Array처럼 처음부터 메모리 크기가 정해져있지 않고, 자료가 추가될 때마다 메로리를 할당받는다.\
  데이터가 추가될 때는 Array처럼 밀어내는 것이 아니라 그냥 순서만 다시 재지정한다.\
  ex. 전학생의 책상을 일렬로 맞춰서 끼워 넣는 것이 아니라 그냥 빈공간에 놓고 순서만 다시 지정해주는 것. (Ch5-1 강의 14분)\
  따라서 데이터 수행속도가 Array보단 빠르지만 해당 element를 찾기 위해선 Pre element를 알아야 하기 때문에 처음부터 하나하나씩 찾아야됨 (Array보다 시간 오래 걸림)
* Stack은 하나씩 밑에서부터 차곡차곡 데이터가 쌓이는 구조이며, 가장 나중에 입력된 자료(맨 꼭대기, Top)가 가장 먼저 출력되는 자료구조이다. (Last In First Out)
> 자료 추가 Operation : push, 자료 삭제 Operation : pop
> 메서드는 Stack 메모리 구조로 저장되어 있으며, Top의 메서드가 순차적으로 실행되어 맨 마지막에 main 메서드로 돌아온다.
> Local, 지역 변수도 Stack 메모리에 저장된다.
* Queue는 가장 먼저 들어온 자료가 가장 먼저 나가는 자료구조이다. (First In First Out, 선입선출)\
  자료는 맨 앞(Front)에서만 출력되고, 맨 뒤(rear)로 들어온다.
> 자료 추가 Operation : Enqueue, 자료 삭제 Operation : Dequeue 
* Stack과 Queue는 Array나 LinkedList로 구현 가능하다.

## 2021-08-02 (5-2~3)
* Tree (비선형 자료구조) : 부모노드와 자식노드로 이루어짐 (부모노드만 있을 수도 있음), 자식노드 개수를 Degree라고 하며 주로 Binary Tree(Degree = 2) 많이 씀.
> Binary Tree : 부모노드에 자식노드가 두 개 이하인 트리
* Heap (Complete Binary Tree) : 자식노드가 다 있는 (Fully Complete Binary Tree) 혹은 몇 개 비어있는 (Complete Binary Tree) 구조이다.
> Heap의 자식노드는 무조건 왼쪽부터 채워진다. (left child node)
> Max Heap의 경우, 자식노드의 값은 부모노드의 값보다 작거나 같으면 된다.
* Binary Search Tree : 일반 이진트리와 다르게 값들이 서로 중복되면 안된다. (Serach이기 때문에)
> 부모의 Left 노드에는 자신보다 작은 값, Right 노드에는 자신보다 큰 값을 넣는다.
> Binary Tree의 구조 상, 값을 찾는 속도가 2배 단위로 증가한다. 자료 검색 평균 시간 log2 (n). ( 2^(time) = n )
* Key : 중복되지 않는 유일한 값
* 부모를 중심으로 왼쪽 자식 -> 부모 -> 오른쪽 자식 순으로 탐색하는 것을 Inorder Traversal 탐색이라 한다.
* 그래프(Graph) : 정점(node = vertex)과 간선(edge)로 이루어진 집합체, 각 노드 간 방향선이 있으며 각 선마다 거리(weight)가 적혀있다.
> 방향성이 없는 경우, 두 노드 간 걸리는 시간은 양측 모두 동일하다. (weight 동일)
* Hashing (해싱) : 검색을 위한 자료 구조, hash 함수가 나머지 연산을 통해 key의 index 값을 반환함. (자료의 위치를 알려줌)\
  key는 유일한 값이며 이에 value 값이 쌍으로 연결됨. 
* 실제 자료구조의 이론은 훨씬 방대하므로 대학 과정에서 좀 더 상세하고 깊게 배울 수 있음.
* 하나의 클래스에 대해 여러 생성자를 정의하는 것을 OverLoading이라고 한다.
* 배열의 구현에 필요한 메서드는 InsertElement, RemoveElement, AddElement 가 있다.(삽입,삭제,추가)

## 2021-08-03 (5-4~5)
* LinkedList는 크게 헤드(첫 번째 노드)에 element를 집어 넣거나, 헤드 포인터(헤드 다음, 첫번째 노드를 가리키는)를 넣는 두 가지 방법이 있다.
* LinkedList에서는 element를 추가하거나 삭제할 때, 반드시 해당 위치의 Previous element를 알아야 한다.
* LinkedList의 마지막 element를 null을 가리킨다.
* LinkedList에서 Node를 삭제 시, Garbage Collector가 수거해간다.
> 실제 LinkedList는 jdk 라이브러리에서 가져와서 사용한다.
* 다른 패키지의 클래스를 가져올 땐 이클립스 편집기에서 해당 패키지를 Import 해준다.(자동으로 안될 시 수동으로 선언해야됨!)
* 멤버 변수는 선언만 해도 알아서 초기화가 된다. (Int는 0, boolean은 false, 객체는 null)




















