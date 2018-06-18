## 14장. 바꾸기 change

요약
* 

TODO
```
$5 + 10CHF = $10(환율이 2:1일 경우)
$5 + $5 = $10
$5 + $5에서 Money 반환하기
(완료) Bank.reduce(Money)
(진행) Money에 대한 통화 변환을 수행하는 Reduce
Reduce(Bank, String)
```

변화는 수용할 만한 것이다. 하지만 이번에는 좀 단순한 변화에 대해 생각해볼 것이다.  
2프랑이 있는데 이걸 달러로 바꾸고 싶다. 이렇게 써놓고 보니 이미 테스트 케이스가 만들어진 것 같다.  

```java
pbulic void testReduceMoneyDifferentCurrency() {
    Bank bank = new Bank();
    bank.addRate("CHF", "USD", 2);
    Money result = bank.reduce(Money.franc(2), "USD");
    assertThat(result).isEqualTo(Money.dollar(1));
}
```

켄트벡은 프랑을 달러로 변환할 때 나누기 2를 한다. (귀찮은 문제는 외면...)  
다음 지저분한 코드로 초록막대 보기

Money
```java
public Money reduce(String to) {
    int rate = (currency.equals("CHF") && to.equals("USD")) ? 2 : 1;
    return new Money(amount / rate, to);
}
```
Money 가 환율에 대해 알게 됨.  
환율에 대한 일은 모두 Bank가 처리해야 한다.  
Expression.reduce()의 인자로 Bank를 넘거야 할 것이다.  

Bank
```java
Money reduce(Expression source, String to) {
    return source.reduce(this, to);
}
```

그리고 구현 부분
Expression
```java
Money reduce(Bank bank, String to);
```

Sum
```java
public Money reduce(Bank bank, String to) {
    int amount = augend.amount + addend.amount;
    return new Money(amount, to);
}
```

Money
```java
public Money reduce(Bank bank, String to) {
    int rate = (currency.equals("CHF") && to.equals("USD")) ? 2 : 1;
    return new Money(amount / rate, to);
}
```

인터페이스에 선언도니 메서드는 공용이어야 하므로 Money의 reduce()도 공용이어야 함.  
이제 환율을 Bank에서 계산할 수 있게 됨.  

Bank
```java
int rate(String from, String to) {
    return (from.equals("CHF") && to.equals("USD")) ? 2 : 1;
}
```
그리고 올바른 환율을 bank에게 물어보자.  

Money
```java
public Money reduce(Bank bank, String to) {
    int rate = bank.rate(currency, to);
    return new Money(amount / rate, to);
}
```

귀찮은 2가 아직도 테스트와 코드 두 뿌ㅜㄴ에 모두 나옴.  
이걸 없애버리려면 Bank 에서 환율푤르 가지고 있다가 필요할 때 찾아볼 수 있게 해야함.  
두 개의 통화와 환율을 매핑시키는 해시 테이블을 사용할 수 있겠음.  
통화 쌍을 해시 테이블의 키로 쓰기 위해 배열ㅇ르 사용할 수 있을까?  
Array.equals()가 각각의 원소에 대한 동치성 검살르 수행하는지 모르겠다.

```java
pbulic void testArrayEquals() {
    assertThat(new Object[] {"abc"}).isEqualTo(new Object[] {"abc"});
}
```
안 된다. 테스트가 실패한다. 키를 위한 객체를 따로 만들어야겠다.

* JUnit4 버전부턴느 배열에 대해서 assertArrayEquals를 사용할 것을 권하고 있음.

Pair
```java
private class Pair {
    private String from;
    private String to;
    
    Paiar(String from, String to) {
        this.from = from;
        this.to = to;
    }
}
```
우린 Pair를 키로 쓸 거니까 equals()와 hashCode()를 구현해야 한다.  
하지만 지금은 리팩토링하는 중에 코드를 작성하는 것이기 때문에 테스트를 작성하지는 않을 것이다.  
우리가 이 리팩토링을 마치고 모든 테스트가 통과한다면, 그때 우리는 그 코드가 실제로 사용되었다고 생각할 수 있다.  
만약 지금 뭘 하는 건지 잘 이해하지 못하는 다른 사람과 프로그래밍하는 상황이거나 로직이 조금 복잡했다면 아마도 별도의 테스틀르 만들고자 했을 것이다.


Pair
```java
public boolean euqlas(Object object) {
    Pair pair = (Pair) object;
    return from.equals(pair.from) && to.equals(pair.to);
}

public int hashCode() {
    return 0;
}
```

0은 최악의 해시 코드.  
하지만 구현하기 쉽고 우리가 빨리 달릴 수 있도록 도와준다는 장점.  
해시 코드를 이대로 둔다면 해시 테이블에서의 검색이 마치 선형 검색과 비슷하게 수행될 것.  
나중에 많은 통활르 다뤄야 할 일이 생기면 그때 실제 측정 데이터를 가지고 개선하게 될 것이다.  
일단, 환율을 저장할 뭔가가 필요  

Bank
```java
private Hashtable rates = new Hashtable();
```

환율을 설정할 수도 있어야 함.

Bank
```java
void addRate(String from, String to, int rate) {
    rates.put(new Pair(from, to), new Integer(rate));
}
```

그리고 필요할 때 환율을 얻어낼 수도 있어야 함.

Bank
```java
int rate(String from, String to) {
    Integer rate = (Integer) rates.goet(new Pair(from, to));
    return tate.intValue();
}
```

빨간 막대. USB에서 USB로의 환율을 요청하면 1이 되어야 한다고 기대함.  

```java
public void testIdentifyRate() {
    assertThat(new Bank().rate("USD", "USD")).isEqualTo(1);
}
```

이제 에러가 총 두개. 하지만 한 곳만 바꿔 주면 두 개가 모두 없어질 것이다.

Bank
```java
int rate(String from, String to) {
    if (from.equals(to)) return 1;
    Integer rate = (INteger) rates.get(new Pair(from, to));
    return rate.intValue();
}
```
초록 막대!

TODO
```
$5 + 10CHF = $10(환율이 2:1일 경우)
(완료) $5 + $5 = $10
$5 + $5에서 Money 반환하기
(완료) Bank.reduce(Money)
(완료) Money에 대한 통화 변환을 수행하는 Reduce
(완료) Reduce(Bank, String)
```

다음 장에서는 마지막 큰 테스트인 '$5 + 10CHF'를 구현할 것이다.

검토
* 필요할 거라고 생각한 인자를 빠르게 추가했다.
* 코드와 테스트 사이에 있는 데이터 중복을 끄집어냈다.
* 자바의 오퍼레이션에 대한 가정을 검사해보기 위한 테스트(testArrayEquals)를 작성했다.
* 별도의 테스트 없이 전용(private) 도우미(helper) 클래스를 만들었다.
* 리팩토링하다가 실수를 했고, 그 문제를 분리하기 위해 또 하나의 테스트를 작성하면서 계속 전진해 가기로 선택함

