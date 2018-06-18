## 7장 사과와 오렌지

TODO
```
Franc와 Dollar 비교하기
```

You can't compare apple and oranges. 서로 다른 걸 비교할 수 없다.

testEquality() 에 추가. 실패한다. Dollar 가 Franc 이라고?
```java
assertThat(new Franc(5)).isNotEqualTo(new Dollar(5));
```

Money equals() 기존
```java
return amount == money.amount;
```

를 다음과 같이 getClass() 끼리 비교 해 준다.
```java
return amount == money.amount
        && getClass().equals(money.getClass());
```

좀 지저분해 보인다. 통화 (currency) 개념이 없다. 앞으로 도입 할거지만 잠시동안은 이대로 둠.


TODO
```
(추가) 통화
```

검토
* 우릴 괴롭히던 결함을 끄집어내서 테스트에 담아냈다.
* 완벽하진 않지만 그럭저럭 봐줄 만한 방법 (getClass())으로 테스트를 통과하게 만들었다.
* 더 많은 동기가 있기 전에는 더 많은 설계를 도입하지 않기도 했다.

