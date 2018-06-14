Franc와 Dollar 비교하기

You can't compare apple and oranges. 서로 다른 걸 비교할 수 없다.

testEquality() 에 추가. 실패한다. Dollar 가 Franc 이라고?
```
assertThat(new Franc(5)).isNotEqualTo(new Dollar(5));
```

```
return amount == money.amount;
```
를 다음과 같이 getClass() 끼리 비교 해 준다.
```
return amount == money.amount
        && getClass().equals(money.getClass());
```

좀 지저분해 보인다. 잠시동안은 이대로 둠.

