## 8장. 객체 만들기
Makin' Objects

요약
* times() 가 거의 같음. Money 를 반환하게 해서 비슷하게 만듦
* Money 두 하위 클래스 제거 해도 될 거 같음. 따로 있는게 쓸모가 없음.
* 하위 클래스 직접적인 참조를 줄여서 추후 제거 할 수 있는데 도움이 되도록 작업 하자
* Money 에 Dollar 를 반환하는 팩토리 메서드 도입해서 직접적인 참조를 줄인다.
* 다음장에서 times() 중복을 걷어낼 것임.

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
(진행) Dollar/Franc 중복
(완료) 공용 equals
공용 times
(앞장에서 완료) Franc와 Dollar 비교하기
통화?
```

두 times() 구현 코드가 거의 똑같음

Franc
```java
    public Franc times(int multiplier) {
        return new Franc(amount * multiplier);
    }
```
Dollar
```java
    public Dollar times(int multiplier) {
        return new Dollar(amount * multiplier);
    }
```

양쪽 모두 Money 를 반환하도록하면 더 비슷함

Franc
```java
    public Money times(int multiplier) {
        return new Franc(amount * multiplier);
    }
```
Dollar
```java
    public Money times(int multiplier) {
        return new Dollar(amount * multiplier);
    }
```

다음 단계로 뭘 해야 할지 명확하지 않음.  
(중요) Money의 두 하위 클래스는 그다지 많은 일을 하는 것 같지 않으므로 아예 제거해버리고 싶다.  
그런데 한번에 그렇게 큰 단계를 밟는 것은 TDD를 효과적으로 보여주기에 적절하지 않을 것 같다.  
하위 클래스에 대한 직접적인 참조가 적어진다면 하위 클래스를 제거하기 위해 한 발짝 더 다가섰다고 할 수 있음.  
Money에 Dollar를 반환하는 팩토리 메서드(factory method)를 도입할 수 있다.
```java
public void testMultiplication() {
    Dollar five = new Dollar(5);
```
팩토리 메서드(factory method) 도입
```java
public void testMultiplication() {
    Dollar five = Money.dollar(5);
```

Money 에 dollar(int amount) 추가. Dollar를 생성하여 반환
```java
public static Dollar dollar(int amount) {
    return new Dollar(amount);
}
```

Dollar 참조를 사라지게 하고 싶다. Dollar 를 Money 로 바꿔준다.
```java
public void testMultiplication() {
    Dollar five = Money.dollar(5);
```

```java
public void testMultiplication() {
    Money five = Money.dollar(5);
```

컴파일러가 Money 에 times() 가 정의되지 않았다고 나온다.  
Money 를 추상 클래스로 변경한 후 Money.times() 선언

Money
```java
public abstract class Money {
...
    abstract public Money times(int multiplier);
```

팩토리 메서드의 선언을 바꾸자 Dollar -> Money

Money
```java
public static Dollar dollar(int amount) {
```

```java
public static Money dollar(int amount) {
```

팩토리 메서드를 테스트 코드의 나머지 모든 곳에서 사용 할 수 있음.

testMultiplication()
```java
    @Test
    public void testMultiplication() {
        Money five = Money.dollar(5);
        assertThat(five.times(2)).isEqualTo(new Dollar(10)); // new Dollar(10) 를 Money.dollar(10) 
        assertThat(five.times(3)).isEqualTo(new Dollar(15)); // new Dollar(15) 를 Money.dollar(15)
    }
```

```java
    assertThat(five.times(2)).isEqualTo(Money.dollar(10));
    assertThat(five.times(3)).isEqualTo(Money.dollar(15));
```

testEquality()
```java
    public void testEquality() {
        assertThat(new Dollar(5)).isEqualTo(new Dollar(5)); // new Dollar(5) -> Money.dollar(5)
        assertThat(new Dollar(5)).isNotEqualTo(new Dollar(6)); // ...
        assertThat(new Franc(5)).isEqualTo(new Franc(5)); // Franc 는 일단 생략
        assertThat(new Franc(5)).isNotEqualTo(new Franc(6)); // 여기도 생략
        assertThat(new Franc(5)).isNotEqualTo(new Dollar(5)); // new Dollar(5) -> Money.dollar(5)
    }
```

변경 후
```java
    public void testEquality() {
        assertThat(Money.dollar(5)).isEqualTo(Money.dollar(5));
        assertThat(Money.dollar(5)).isNotEqualTo(Money.dollar(6));
        assertThat(new Franc(5)).isEqualTo(new Franc(5));
        assertThat(new Franc(5)).isNotEqualTo(new Franc(6));
        assertThat(new Franc(5)).isNotEqualTo(Money.dollar(5));
    }
```

franc 도 변경
```java
    public void testEquality() {
        assertThat(Money.dollar(5)).isEqualTo(Money.dollar(5));
        assertThat(Money.dollar(5)).isNotEqualTo(Money.dollar(6));
        assertThat(Money.franc(5)).isEqualTo(Money.franc(5)); // 여기
        assertThat(Money.franc(5)).isNotEqualTo(Money.franc(6)); // 여기
        assertThat(Money.franc(5)).isNotEqualTo(Money.dollar(5)); // 여기
    }
```

testFrancMultiplication을 변경하려고 하다보니 이 테스트가 검사하는 로직 중 Dollar 곱하기 테스트에 의해 검사되지 않는 부분은 하나도 없음.
아직 확인은 없으니 두고 TODO 에 추가

TODO 추가
```  
testFrancMultiplication을 지워야 할까?
```


testFrancMultiplication - before
```java
    public void testFrancMultiplication() {
        Franc five = new Franc(5); // 여기
        assertThat(five.times(2)).isEqualTo(new Franc(10)); // 여기
        assertThat(five.times(3)).isEqualTo(new Franc(15)); // 여기
    }
```

testFrancMultiplication - after
```java
    public void testFrancMultiplication() {
        Money five = Money.franc(5);
        assertThat(five.times(2)).isEqualTo(Money.franc(10));
        assertThat(five.times(3)).isEqualTo(Money.franc(15));
    }
```

Money 에 franc(int amount) 구현

Money
```java
    public static Money franc(int amount) {
        return new Franc(amount);
    }
```


검토
* 동일한 메서드(times)의 두 변이형 메서드 서명부를 통일시킴으로써 중복 제거를 향해 한 단계 더 전진했다.
* 최소한 메서드 선언부만이라도 공통 상위 클래스(superclass)로 옮겼다.
* 팩토리 메서드를 도입하여 테스트 코드에서 콘크리트 하위 클래스의 존재 사실을 분리해냈다.
* 하위 클래스가 사라지면 몇몇 테스트는 불필요한 여분의 것이 된다는 것을 인식했다. 하지만 일단 그냥 뒀다.

