TODO
```
amount를 private으로 만들기
```

동치성(equality)문제를 정의했음. 이를 이용하여 테스트가 조금 더 많은 이야기를 해줄 수 있도록 만들기.
개념적으로 Dollar.times() 연산은 호출을 받은 객체의 값에 인자로 받은 곱수만큼 곱한 값을 갖는 Dollar를 반환해야 함.
하지만 테스트는 그렇지 않음.

product.amount 와 10 으로 비교하는데 이를 Dollar 로 비교 할 것임

```
assertThat(product.amount).isEqualTo(10);
```
를 
```
assertThat(product).isEqualTo(new Dollar(10));
```

```
assertThat(product.amount).isEqualTo(15);
```

를
```
assertThat(product).isEqualTo(new Dollar(15));
```

임시 변수인 product 는 쓸모 없음. 인라인 시키자.
```
        Dollar product = five.times(2);
        assertThat(product).isEqualTo(new Dollar(10));
        product = five.times(3);
        assertThat(product).isEqualTo(new Dollar(15));

```
를
```
        assertThat(five.times(2)).isEqualTo(new Dollar(10));
        assertThat(five.times(3)).isEqualTo(new Dollar(15));
```

Dollar 의 amount 를 private 로 바꿀 수 있음.
```
public int amount;
```
를
```
private int amount;
```

DONE
```
amount를 private으로 만들기
```

검토
* 오직 테스트를 향상시키기 위해서만 개발된 기능을 사용했다.
* 두 테스트가 동시에 실패하면 망한다는 점을 인식했다.
* 위험 요소가 있음에도 계속 진행했다.
* 테스트와 코드 사이의 결합도를 낮추기 위해, 테스트하는 객체의 새기능을 사용했다.