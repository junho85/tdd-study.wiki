## 9장. 우리가 사는 시간
Times We're Livin' In

영어에서 시간과 곱하기가 모두 time

요약
* 통화 개념 도입.
* currency 변수 선언과 currency() 구현을 위로 올림
* 생성자가 동일해졌음. 구현을 상위 클래스에 올림
* TDD 작업 보폭은 알아서 조절한다
  * 답답하면 넓히고, 불안하면 줄이고

TODO
```
$5 + 10CHF = $10(환율이 2:1일 경우)
(완료) $5 x 2 = $10
(완료) amount를 private으로 만들기
(완료) Dollar 부작용?
Money 반올림?
(완료) equals()
hashCode()
Equal null
Equal object
(완료) 5CHF x 2 = 10CHF
Dollar/Franc 중복
(완료) 공용 equals
공용 times
(완료) Franc와 Dollar 비교하기
(진행) 통화?
testFrancMultiplication 제거
```

통화 개념을 어떻게 테스트

통화를 표현하기 위한 복잡한 객체들을 원할 수도 있다. 그리고 그 객체들이 필요한 만큼만 만들어지도록 하기 위해 경량 팩토리(flyweight factories)를 사용할 수 있을 것이다. 하지만 당분간은 그런 것들 대신 문자열을 쓰자.

```java
    public void testCurrency() {
        assertThat(Money.dollar(1).currency()).isEqualTo("USD");
        assertThat(Money.franc(1).currency()).isEqualTo("CHF");
    }
```

Money에 currency() 메서드 선언

Money
```java
public abstract String currency();
```

Franc
```java
    public String currency() {
        return "CHF";
    }
```

Dollar
```java
    public String currency() {
        return "USD";
    }
```

Franc
```java
    private String currency;

    public Franc(int amount) {
        this.amount = amount;
        currency = "CHF";
    }

    @Override
    public String currency() {
        return currency;
    }
```

Dollar
```java
    private String currency;

    public Dollar(int amount) {
        this.amount = amount;
        currency = "USD";
    }

    @Override
    public String currency() {
        return currency;
    }
```

currency 변수 선언과 currency() 구현 Money 로 올리기 (push up)
```java
    protected String currency;
    public String currency() {
        return currency;
    }
```

문자열 'USD'와 'CHF'를 정적 팩토리 메서드로 옮긴다면 두 생성자가 동일해질 것이고, 그렇다면 공통 구현을 만들 수 있을 것이다.
생성자에 currency 추가
```java
    public Franc(int amount, String currency) {
        this.amount = amount;
        currency = "CHF";
    }
```

일단 깨지는 곳에 null
Money
```java
    public static Money franc(int amount) {
        return new Franc(amount, null);
    }
```

Franc
```java
    public Franc times(int multiplier) {
        return new Franc(amount * multiplier, null);
    }
```

하던 일을 중단하고 다른 일을 하는 상태에서 그 일을 또 중단하지는 않는다. 진행하기 전에 times()를 정리

Franc
```java
    public Money times(int multiplier) {
        return Money.franc(amount * multiplier);
    }
```

Money
null -> "CHF"
```java
    public static Money franc(int amount) {
        return new Franc(amount, "CHF");
    }
```

```java
    public Franc(int amount, String currency) {
        this.amount = amount;
        this.currency = currency;
    }
```

Dollar 도 고치자
Money
```java
    public static Money dollar(int amount) {
        return new Dollar(amount, "USD");
    }
```

Dollar
```java
    public Money times(int multiplier) {
        return Money.dollar(amount * multiplier);
    }
```

종종걸음으로 진행하는 것이 답답하면 보폭을 조금 넓혀라. 성큼성큼 걷는 것이 불안하면 보폭을 줄여라.  
TDD란 조종해 나가는 과정. (조정 아닌가?)  
이쪽으로 조금, 저쪽으로 조금. 지금도, 그리고 앞으로도 정해진 올바른 보폭이라는 것은 존재하지 않음.  

두 생성자가 동일해 졌으니, 구현을 상위 클래스로 올림.

Money
```java
    public Money(int amount, String currency) {
        this.amount = amount;
        this.currency = currency;
    }
```

Dollar
```java
    public Dollar(int amount, String currency) {
        super(amount, currency);
    }
```

Franc
```java
    public Franc(int amount, String currency) {
        super(amount, currency);
    }
```

times()를 상위 클래스로 올리고 하위 클래스들을 제거할 준비가 거의 다 됨.

지금까지 한 것 검토
* 큰 설계 아이디어를 다루다가 조금 곤경에 빠짐. 그래서 좀 전에 주목했던 더 작은 작업을 수행
* 다른 부분들을 호출자(팩토리 메서드)로 옮김으로써 두 생성자를 일치시킴
* times()가 팩토리 메서드를 사용하도록 만들기 위해 리팩토링을 잠시 중단
* 비슷한 리팩토링(Franc에 했던 일을 Dollar에도 적용)을 한번의 큰 단계로 처리
* 동일한 생성자들을 상위 클래스로 올림