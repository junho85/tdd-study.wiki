## 11장. 모든 악의 근원
The Root of all Evil

요약
* 하위 클래스 Dollar, Franc 제거
* 불필요 테스트 제거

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
* (진행) Dollar/Franc 중복
(완료) 공용 equals
(완료) 공용 times
(완료) Franc와 Dollar 비교하기
(완료) 통화?
testFrancMultiplication 제거
```
"testFrancMultiplication 제거" 도 할 것이다.

두 하위 클래스 Dollar와 Franc에는 생성자밖에 없음.  
단지 생성자 때문에 하위 클래스가 있을 필요는 없기 때문에 하위 클래스를 제거하는게 좋겠음.  
코드의 의미를 변경하지 않으면서도 하위 클래스에 대한 참조를 상위 클래스에 대한 참조로 변경할 수 있음.  

일단 Money.franc() 고치기

Money. return new Money
```java
static Money franc(int amount) {
    return new Money(amount, "CHF");
}
```

Money.dollar()도

Money. return new Money
```java
static Money dollar(int amount) {
    return new Money(amount, "USD");
}
```

이제 Dollar에 대한 참조는 하나도 남아 있지 않음.  
Dollar를 지울 수 있게 됨.  

그런데 Franc은 아직 테스트 코드에서 참조함.
```java
public void testDifferentClassEquality() {
    assertThat(new Money(10, "CHF")).isEqualTo(new Franc(10, "CHF")));
}
```

기존 동치성 테스트로 이미 충분하다.
```java
    public void testEquality() {
        assertThat(Money.dollar(5)).isEqualTo(Money.dollar(5));
        assertThat(Money.dollar(5)).isNotEqualTo(Money.dollar(6));
        assertThat(Money.franc(5)).isEqualTo(Money.franc(5));
        assertThat(Money.franc(5)).isNotEqualTo(Money.franc(6));
        assertThat(Money.franc(5)).isNotEqualTo(Money.dollar(5));
    }
```

좀 과함. 세 번째, 네 번째가 첫 번째, 두 번째 중복되므로 제거
```java
    public void testEquality() {
        assertThat(Money.dollar(5)).isEqualTo(Money.dollar(5));
        assertThat(Money.dollar(5)).isNotEqualTo(Money.dollar(6));
        assertThat(Money.franc(5)).isNotEqualTo(Money.dollar(5));
    }
```

testDifferentClassEquality() 제거  
Franc 클래스를 제거하려는 중이기 때문에, Franc이 있을 경우에 시스템이 작동하는지 확인하는 테스트는 도움이 안되고 짐만 됨  

Franc 와 함께 testFrancMultiplication() 제거

작업 검토
* 하위 클래스의 속을 들어내는 걸 완료하고, 하위 클래스를 삭제함
* 기존의 소스 구조에서는 필요했지만 새로운 구조에서는 필요 없게 된 테스트 제거