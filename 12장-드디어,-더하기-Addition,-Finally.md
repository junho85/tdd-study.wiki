## 12장. 드디어, 더하기
Addition, Finally

요약
* 보폭을 좀 빠르게 함
* 더하기 구현
* $5 + 10CHF 는 아직 어려움
* 좀 더 간단하게 $5 + $5 먼저 해보자
* 참조통화 (reference currency) 는 여러 환율 쓰기 어려우니 안씀
* Money 와 비슷하게 동작하지만 두 Money 의 합을 나타내는 객체 만들기
* 수식. Expression.
* reduced(축약된) Expression. 그걸 쓰는 은행 (Bank)

용어
* 메타포 metaphor - 행동, 개념, 물체 등이 지닌 특성을 그것과는 다르거나 상관없는 말로 대체하여, 간접적이며 암시적으로 나타내는 일

TODO 정리
```
$5 + 10CHF = $10(환율이 2:1일 경우)
```

TODO 추가
```
$5 + 10CHF = $10(환율이 2:1일 경우)
(추가)(진행) $5 + $5 = $10
```
간단한 예, $5 + $5 = $10 에서 시작해보자.


testSimpleAddition 테스트 작성. plus(Money) 메서드.
```java
public void testSimpleAddition() {
    Money sum = Money.dollar(5).plus(Money.dollar(5));
    assertThat(sum).isEqualTo(Money.dollar(10);
}
```
plus 가 없어서 에러

Money.dollar(10)을 반환하는 가짜 구현을 할 수도 있지만, 어떻게 구현할지 명확하므로 다음과 같이 함

Money
```java
Money plus(Money addend) {
    return new Money(amount + addend.amount, currency);
}
```
테스트 통과

속도를 좀 내보려고 한다. 테스트를 작성하는 속도를 늦추겠음.  

설계상 가장 어려운 제약은 다중 통화 사용에 대한 내용을 시스템의 나머지 코드에게 숨기고 싶다는 점  
한 가지 가능한 전략은 모든 내부값을 참조통화로 전환하는 것  
(역자 주: 참조통화(reference currency)는 복합 채권이나 환전 등에서 기준이 되는 화폐를 말함)  
대신, 편하게 여러 환율을 표현할 수 있으면서도 산술 연산 비슷한 표현들을 여전히 산술 연산처럼 다룰 수 있는 해법이 있으면 좋을 것 같음.  
객체가 우리를 구해줄 것이다.  
가지고 있는 객체가 우리가 원하는 방식으로 동작하지 않을 경우엔 그 객체와 외부 프로토콜이 같으면서 내부 구현은 다른 새로운 객체(imposter, 타인을 사칭하는 사기꾼)를 만들 수 있다.  

해법은 Money와 비슷하게 동작하지만 사실은 두 Money의 합을 나타내는 객체를 만든는 것이다.  
이 아이디어를 설명하기 위한 몇 가지 다른 메타폴르 생각해봤다.  
한 가지는 Money의 합을 마치 지갑처럼 취급하는 것이다.  
한 지갑에는 금액과 통화가 다른 여러 화폐들이 들어갈 수 있다.  

또 다른 메타포는 '(2 + 3) x 5'와 같은 수식. 우리 경우엔 '($2 + 3CHF) x 5'가 되겠지만, 이렇게 하면 Money를 수식의 가장 작은 단위로 볼 수 있음.  
연산의 결과로 Expression들이 생기는데, 그 중 하나는 Sum(합)이 될 것이다.  
연산 (포트폴리오의 값을 합산하는 것 등)이 완료되면, 환율을 이용해서 결과 Expressionㅇ르 단일 통화로 축약할 수 있다.  
이 메타포를 테스트에 적용해보자. 마지막 줄은 다음과 같이 끝날 것이다.

테스트 추가. reduce 된 결과가 10달러.
```java
public void testSimpleAddition() {
    ...
    assertThat(reduced).isEqualTo(Money.dollar(10));
}
```

reduced(축약된)란 이름의 Expression은 Expression에 환율을 적용함으로써 얻어진다.  
실세계에서 환율이 적용되는 곳은 은행
```java
public void testSimpleAddition() {
    ...
    Money reduced = bank.reduce(sum, "USD");
    assertThat(reduced).isEqualTo(Money.dollar(10));
}
```

(은행과 수식 메타포를 섞은 게 조금 이상하긴 하다. 일단 자초지종을 다 살펴본 뒤에 문학적 가치를 논하자.)  
우린 지금 설계상 중요한 결정을 내렸다. 단순히 '...reduce = sum.reduce("USD", bank)'라고 쓸 수도 있었다.  
왜 Bank 가 (reduce()를 수행할) 책임을 맡아야 하나? 한 가지 답은 "그게 제일 먼저 떠올랐다."는 건데, 이건 별로 유익하지 않ㄴ다.  
왜 축약이 수식이 아닌 은행의 책임이어야 한다는 생각이 머리에 떠올랐을까? 현재 내가 설명할 수 있는 것은 다음과 같다.

* Expression은 우리가 하려고 하는 일의 핵심에 해당한다. 나는 핵심이 되는 객체가 다른 부분에 대해서 될 수 있는 한 모르도록 노력한다. 그렇게 하면 핵심 객체가 가능한 오랫 동안 유연할 수 있다. (게다가 테스트하기에 쉬울 뿐 아니라, 재활용하거나 이해하기에 모두 쉬운 상태로 남아 있을 수 있다.)
* Expression과 관련이 있는 오퍼레이션이 많을 거라고 상상할 수 있다. 만약에 모든 오퍼레이션을 Expression에만 추가한다면 Expression은 무한히 컺리 것이다.

이러한 생각들이 충분히 이유가 되지는 ㅇ낳겠지만, 당장 이렇게 진행하기로 결정하기엔 부족함이 없다.  
또한 Bank가 별 필요 없게 된다면 축약을 구현할 책임을 Expression으로 기꺼이 옮길 생각도 있다.  
이 간단한 에제에서 Bank가 할 일은 정말 하나도 없다. 일단 객체만 하나 있다면 오케이다.  
```java
public void testSimpleAddition() {
    ...
    Bank bank = new Bank();
    Money reduced = bank.reduce(sum, "USD");
    assertThat(reduced).isEqualTo(Money.dollar(10));
}
```

두 Money의 합은 Expression 이어야 한다.
```java
public void testSimpleAddition() {
    ...
    Expression sum = five.plus(five);
    Bank bank = new Bank();
    Money reduced = bank.reduce(sum, "USD");
    assertThat(reduced).isEqualTo(Money.dollar(10));
}
```

$5를 만드는건 간단하다.
```java
public void testSimpleAddition() {
    // 앞에 두 줄 제거
    Money five = Money.dollar(5);
    Expression sum = five.plus(five);
    Bank bank = new Bank();
    Money reduced = bank.reduce(sum, "USD");
    assertThat(reduced).isEqualTo(Money.dollar(10));
}
```

Expression 인터페이스가 필요 (클래스로 만들어도 되겠지만 인터페이스가 더 가벼움)

Expression
```java
interface Expression
```

Money.plus()는 Expression을 반환해야 함

Money
```java
Expression plus(Money addend) {
    return new Money(amount + addend.amount, currency);
}
```

이건 Money가 Expression을 구현해야 한다는 뜻 (쉽다. Expression에는 아직 아무 연산도 없으니까.)

Money
```java
class Money implements Expression
```

이제 빈 Bank 클래스가 필요

Bank
```java
class Bank
```

reduce() 스텁 있어야 함

Bank
```java
Money reduce(Expression source, String to) {
    return null;
}
```

컴파일은 되지만 테스트 실패. 가짜 구현

Bank
```java
Money reduce(Expression source, String to) {
    return Money.dollar(10);
}
```
초록막대. 리팩토링할 준비가 됨.

검토
* 큰 테스트를 작은 테스트 ($5 + 10CHF에서 $5 + $5로)로 줄여서 발전을 나타낼 수 있도록 함
* 우리에게 필요한 계산(computation)에 대한 가능한 메타포들을 신중히 생각해 봄
* 새 메타포에 기반하여 기존의 테스트를 재작성
* 테스트를 빠르게 컴파일
* 그리고 테스트를 실행
* 진짜 구현을 만들기 위해 필요한 리팩토링을 약간의 전율과 함께 기대
