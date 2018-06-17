Dollar/Franc 중복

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

Money 를 반환하도록하면 더 비슷함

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

하위 클래스에 대한 직접적인 참조가 적어진다면 하위 클래스를 제거하기 위해 한 발짝 더 다가섰다고 할 수 있음. Money에 Dollar를 반환하는 팩토리 메서드(factory method)를 도입할 있다.
```
public void testMultiplication() {
    Dollar five = new Dollar(5);
```

```
public void testMultiplication() {
    Dollar five = Money.dollar(5);
```

Money 에 dollar(int amount) 추가
```
public static Dollar dollar(int amount) {
    return new Dollar(amount);
}
```

Dollar 를 Money 로 바꿔준다.
```java
public void testMultiplication() {
    Dollar five = Money.dollar(5);
```

```java
public void testMultiplication() {
    Money five = Money.dollar(5);
```

Money 에 times() 가 정의되지 않았다고 나온다.

Money 를 추상 클래스로 변경한 후 Money.times() 선언

```java
public abstract class Money {
...
    abstract public Money times(int multiplier);
```

```
public static Dollar dollar(int amount) {
```

```
public static Money dollar(int amount) {
```

팩토리 메서드를 테스트 코드의 나머지 모든 곳에서 사용 할 수 있음.

```
    @Test
    public void testMultiplication() {
        Money five = Money.dollar(5);
        assertThat(five.times(2)).isEqualTo(new Dollar(10));
        assertThat(five.times(3)).isEqualTo(new Dollar(15));
    }
```

```
        assertThat(five.times(2)).isEqualTo(Money.dollar(10));
        assertThat(five.times(3)).isEqualTo(Money.dollar(15));
```

```java
    public void testEquality() {
        assertThat(new Dollar(5)).isEqualTo(new Dollar(5));
        assertThat(new Dollar(5)).isNotEqualTo(new Dollar(6));
        assertThat(new Franc(5)).isEqualTo(new Franc(5));
        assertThat(new Franc(5)).isNotEqualTo(new Franc(6));
        assertThat(new Franc(5)).isNotEqualTo(new Dollar(5));
    }
```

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
        assertThat(Money.franc(5)).isEqualTo(Money.franc(5));
        assertThat(Money.franc(5)).isNotEqualTo(Money.franc(6));
        assertThat(Money.franc(5)).isNotEqualTo(Money.dollar(5));
    }
```

```
    public void testFrancMultiplication() {
        Franc five = new Franc(5);
        assertThat(five.times(2)).isEqualTo(new Franc(10));
        assertThat(five.times(3)).isEqualTo(new Franc(15));
    }
```

```
    public void testFrancMultiplication() {
        Money five = Money.franc(5);
        assertThat(five.times(2)).isEqualTo(Money.franc(10));
        assertThat(five.times(3)).isEqualTo(Money.franc(15));
    }
```

franc 구현
```java
    public static Money franc(int amount) {
        return new Franc(amount);
    }
```

testFrancMultiplication을 지워야 할까?