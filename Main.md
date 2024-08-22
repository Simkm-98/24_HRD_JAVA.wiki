# 객체지향프로그래밍 기초

객체 지향 프로그래밍(Object-Oriented Programming, OOP)은 프로그래밍 패러다임의 하나로, 프로그램을 객체들의 모임으로 파악하고 설계하는 방법론이다. 이 방식은 현실 세계의 사물이나 개념을 프로그래밍에 반영하여 보다 직관적이고 유지보수가 쉬운 코드를 작성할 수 있게 해준다.

* 객체 지향 프로그래밍의 주요 특징과 개념:

* 객체(Object):

- 데이터(속성)와 그 데이터를 처리하는 메서드(행위)를 하나의 단위로 묶은 것이다.
- 실제 세계의 사물이나 개념을 프로그램에서 표현한 것이다.


* 클래스(Class):

- 객체를 만들기 위한 템플릿 또는 청사진이다.
- 객체가 가져야 할 속성과 메서드를 정의한다.


* 캡슐화(Encapsulation):

- 데이터와 그 데이터를 처리하는 메서드를 하나로 묶는 것이다.
- 데이터를 외부로부터 보호하고, 객체 내부 구현을 숨긴다.


* 상속(Inheritance):

- 기존 클래스의 속성과 메서드를 새로운 클래스가 재사용할 수 있게 하는 메커니즘이다.
- 코드 재사용성을 높이고 계층적 관계를 표현할 수 있다.

![image](https://github.com/user-attachments/assets/919d38c8-65b3-4490-bc5c-551f3cdd6b6e)

* 다형성(Polymorphism):

- 같은 이름의 메서드가 다른 기능을 할 수 있도록 하는 개념이다.
- 오버로딩(Overloading)과 오버라이딩(Overriding)을 통해 구현된다.


* 추상화(Abstraction):

- 복잡한 시스템에서 핵심적인 개념 또는 기능을 간추려 내는 것이다.
- 불필요한 세부 사항을 감추고 중요한 부분만 드러낸다.



## JAVA

* 1. 자바 설치
https://www.oracle.com/kr/java/technologies/downloads/#jdk22-windows

* 2. 이클립스 설치
https://www.eclipse.org/downloads/

* 3. d2codingfont 
https://github.com/naver/d2codingfont

* 4. java api
https://docs.oracle.com/javase/8/docs/api/

## SOLID원칙, 객체지향 설계원칙

* **1. 단일 책임 원칙 (Single Responsiblity Principle)**
- 모든 클래스는 각각 하나의 책임만 가져야 한다. 클래스는 그 책임을 완전히 캡슐화해야 함을 말한다.
사칙연산 함수를 가지고 있는 계산 클래스가 있다고 치자. 이 상태의 계산 클래스는 오직 사칙연산 기능만을 책임진다. 이 클래스를 수정한다고 한다면 그 이유는 사직연산 함수와 관련된 문제일 뿐이다.

* **2. 개방-폐쇄 원칙 (Open Closed Principle)**
- 확장에는 열려있고 수정에는 닫혀있는. 기존의 코드를 변경하지 않으면서( Closed), 기능을 추가할 수 있도록(Open) 설계가 되어야 한다는 원칙을 말한다.
캐릭터를 하나 생성한다고 할때, 각각의 캐릭터가 움직임이 다를 경우 움직임의 패턴 구현을 하위 클래스에 맡긴다면 캐릭터 클래스의 수정은 필요가없고(Closed) 움직임의 패턴만 재정의 하면 된다.(Open)

* **3. 리스코프 치환 원칙 (Liskov Substitution Principle)**
- 자식 클래스는 언제나 자신의 부모 클래스를 대체할 수 있다는 원칙이다. 즉 부모 클래스가 들어갈 자리에 자식 클래스를 넣어도 계획대로 잘 작동해야 한다.
자식클래스는 부모 클래스의 책임을 무시하거나 재정의하지 않고 확장만 수행하도록 해야 LSP를 만족한다.

* **4. 인터페이스 분리 원칙 (Interface Segregation Principle)**
- 한 클래스는 자신이 사용하지않는 인터페이스는 구현하지 말아야 한다. 하나의 일반적인 인터페이스보다 여러개의 구체적인 인터페이스가 낫다.

* **5. 의존 역전 원칙 (Dependency Inversion Principle)**
- 의존 관계를 맺을 때 변화하기 쉬운 것 또는 자주 변화하는 것보다는 변화하기 어려운 것, 거의 변화가 없는 것에 의존하라는 것이다. 한마디로 구체적인 클래스보다 인터페이스나 추상 클래스와 관계를 맺으라는 것이다.

refactoring and design-patterns  사이트
https://refactoring.guru/ko