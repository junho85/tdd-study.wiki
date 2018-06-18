TODO 정리
```
$5 + 10CHF = $10(환율이 2:1일 경우)
```

더하기
```
$5 + $5 = $10
```

```java
public void testSimpleAddition() {
    Money sum = Money.dollar(5).plus(Money.dollar(5));
    assertThat(sum).isEqualTo(Money.dollar(10);
}
```

Money.dollar(10)을 반환하는 가짜 구현을 할 수도 있지만, 어떻게 구현할지 명확하므로 다음과 같이 함
Money
```java
Money plus(Money addend) {
    return new Money(amount + addend.amount, currency);
}
```
속도를 좀 내보려고 한다.
테스트를 작성하는 속도를 늦추겠음.

...


검토
* 큰 테스트를 작은 테스트 ($5 + 10CHF에서 $5 + $5로)로 줄여서 발전을 나타낼 수 있도록 함
* 우리에게 필요한 계산(computation)에 대한 가능한 메타포들을 신중히 생각해 봄
* 새 메타포에 기반하여 기존의 테스트를 재작성
* 테스트를 빠르게 컴파일
* 그리고 테스트를 실행
* 진짜 구현을 만들기 위해 필요한 리팩토링을 약간의 전율과 함께 기대
