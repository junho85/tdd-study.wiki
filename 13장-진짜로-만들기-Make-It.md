## 13장. 진짜로 만들기

요약
* Money.dollar(10) 을 $5 + $5 로. Expression sum = five.plus(five)
* Sum

TODO
```
$5 + 10CHF = $10(환율이 2:1일 경우)
(진행) $5 + $5 = $10
```

모든 중복을 제거하기 전까지는 $5 + $5 테스트에 완료 표시를 할 수 없다.  
코드 중복은 없지만 데이터 중복이 있다. 가짜 구현에 있는 $10는

Bank
```java
Money reduce(Expression source, String to) {
    return Money.dollar(10);
}
```
사실 테스트 코드에 있는 $5 + $5 와 같음.

```java
public void testSimpleAddition() {
    Money five = Money.dollar(5);
    Expression sum = five.plus(five);
    Bank bank = new Bank();
    Money reduced = bank.reduce(sum, "USD");
    assertThat(reduced).isEqualTo(Money.dollar(10));
}
```

이전에는 가짜 구현이 있을 때 진짜 구현으로 거꾸로 작업해 가는 것이 명확했음.  
단순히 상수를 변수로 치환하는 일이었음.  
그렇지만 이번에는 어떻게 거꾸로 작업해야 할지 분명하지 않음.  
그래서 조금 불확실한 감이 있긴 하지만 순방향으로 작업해보자.  

TODO 추가
```
(추가) $5 + $5에서 Money 반환하기
```

우선, Money.plus()는 그냥 Money가 아닌 Expression(Sum)을 반환해야 함.


```java
public void testPlusReturnSum() {
    Money five = Money.dollar(5);
    Expression sum = five.plus(five);
    Sum sum = (Sum) result;
    assertThat(sum.augend).isEqualTo(five);
    assertThat(sum.addend).isEqualTo(five);
}
```
덧셈의 첫 인자를 피가산수(augend)라고 부름.  

이 코드를 컴파일하기 위해선 augend와 addend 필드를 가지는 Sum 클래스가 필요

Sum
```java
class Sum {
    Money augend;
    Money addend;
}
```

Money.plus()는 Sum이 아닌 Money를 반환하게 되어 있기 때문에, 이 코든느 ClassCastException을 발생시킴.

Money
```java
Expression plus(Money addend) {
    return new Sum(this, addend);
}
```

Sum 생성자도 필요

Sum
```java
Sum(Money augend, Money addend) {
}
```

그리고 Sum은 Expression의 일종이어야 함
Sum
```java
class Sum implements Expression
```
컴파일되는 상태. 테스트는 실패. 이유는 Sum 생성자에서 필드를 설정하지 않기 때문.  
(필드를 직접 초기화하는 식으로 가짜 구현을 할 수 있지만, 앞에서 말한 바와 같이 이제 좀 빠르게 진행)

Sum
```java
Sum(Money augend, Money addend) {
    this.augend = augend;
    this.addend = addend;
}
```

이제 Bank.reduce()는 Sum을 전달받음. 만약 Sum이 가지고 있는 Money의 통화가 모두 동일하고, reduce를 통해 얻어내고자 하는 Money의 통화 역시 같다면, 결과는 Sum 내에 있는 Money들의 amount를 합친값을 갖는 Money 객체여야 함.

```java
public void testReduceSum() {
    Expression sum = new Sum(Money.dollar(3), Money.dollar(4));
    Bank bank = new Bank();
    Money result = bank.reduce(sum, "USD");
    assertThat(result).isEqualTo(Money.dollar(7));
}
```

현존 테스트가 깨지도록 인자를 선택했음. 우리가 Sum을 계산하면 (지금의 단순화된 환경 하에서는) 결과는 Money가 되어야 하며, 그 Money의 양은 두 Money 양의 합이고, 통환느 우리가 축약한느 통화여야 함.

Bank
```java
Money reduce(Expression source, String to) {
    Sum sum = (Sum) source;
    int amount = sum.augend.amount + sum.addend.amount;
    return new Money(amount, to);
}
```

이 코드는 다음 두 가지 이유로 지저분함.
* 캐스팅(형변환). 이 코드는 모든 Expression에 대해 작동해야 함.
* 공용(public) 필드와 그 필드들에 대한 두 단계에 걸친 레퍼런스.

Bank
```java
Money reduce(Expression source, String to) {
    Sum sum = (Sum) source;
    return sum.reduce(to);
}
```

Sum
```java
public Money reduce(String to) {
    int amount = augend.amount + addend.amount;
    return new Money(amount, to);
}
```

TODO 추가
```
(추가) Bank.reduce(Money)
```
(Bank.reduce()의 인자로 Money를 넘겼을 경우를 어떻게 구현, 테스트 할 것인지 상기시키기 위해 테스트 항목을 하나 추가)


막대가 초록색이고 위의 코드에 대해 더 할 것이 명확하지 않음. 일단 그 테스트를 작성
```java
public void testReduceMoney() {
    Bank bank = new Bank();
    Money result = bank.reduce(Money.dollar(1), "USD");
    assertThat(result).isEqualTo(Money.dollar(1));
}
```

Bank
```java
money reduce(Expression source, String to) {
    if (source instanceof Money) return (Money) source;
    Sum sum = (Sum) source;
    return sum.reduce(to);
}
```
지저분하다. 그래도 초록 막대 상태이므로 리팩토링을 할 수 있다.  
클래스를 명시적으로 검사한느 코드가 있을 때에는 항상 다형성(polymorphism)을 사용하도록 바꾸는 것이 좋음.  
Sum은 reduce(String)를 구현하므로, Money도 그것을 구현하도록 만든다면 reduce()를 Expression 인터페이스에도 추가할 수 있게 됨.  

Bank
```java
Money reduce(Expression source, String to) {
    if (source instanceof Money)
        return (Money) source.reduce(to);
    Sum sum = (Sum) source;
    return sum.reduce(to);
}
```

Money
```java
public Money reduce(String to) {
    return this;
}
```

Expression 인터페이스에 reduce(String)를 추가하면,

Expression
```java
Money reduce(String to);
```
지저분한 캐스팅과 클래스 검사 코드를 제거할 수 있다.

Bank
```java
Money reduce(Expression source, String to) {
    return source.reduce(to);
}
```

Expression과 Bank에 이름은 동일하지만 매개 변수 형이 다른 메서드가 있다는 것이 만족스럽지 않음.  
켄트벡은 자바에서는 이런 종류의 문제에 대한 만족할 만한 일반적 해법을 찾지 못했음.  
키워드 매개 변수를 지원하는 언어에서는 Bank.reduce(Expression, String)와 Expression.reduce(String)의 차이점에 대한 의도를 명백히 표현할 수 있도록 문법 차원에서 지원을 해준다.  
ex) 파이썬에서 reduce(source=myexpression, to="USD") 와 reduce(to="USD") 식으로 매개 변수의 이름을 명시화해서 의도를 분명히 드러낼 수 있음.  
위치 매개 변수(positional parameters)만으로는 두 메서드가 어떻게 다른지에 대해 코드에 명확히 담아내는 것이 쉽지 않음.

TODO
```
$5 + 10CHF = $10(환율이 2:1일 경우)
(진행) $5 + $5 = $10
$5 + $5에서 Money 반환하기
(완료) Bank.reduce(Money)
(추가) Money에 대한 통화 변환을 수행하는 Reduce
(추가) Reduce(Bank, String)
```
...


다음 장에서는 통화를 실제로 전환하는 기능을 구현해볼 것이다.

지금까지 작업 검토
* 모든 중복이 제거되기 전까지는 테스트를 통과한 것으로 치지 않았음
* 구현하기 위해 역방향이 아닌 순방향으로 작업했음
* 앞으로 필요할 것으로 예상되는 객체(Sum)의 생성을 강요하기 위한 테스트를 작성했음
* 빠른 속도로 구현하기 시작했음(Sum의 생성자)
* 일단 한 곳에 캐스팅을 이용해서 코드를 구현했다가, 테스트가 돌아가자 그 코드를 적당한 자리로 옮김
* 명시적인 클래스 검사를 제거하기 위해 다형성을 사용함