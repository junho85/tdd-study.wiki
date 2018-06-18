## 4장. 프라이버시
Privacy

요약
* 동치성문제를 해결하기 위해 Dollar 반환하도록 변경
* 하다 보니 임시 변수 product 는 쓸모 없음. 인라인
* 그렇게 하고 나니 amount 직접 사용할 일 없음. private 로 바꾸기.


TODO
```
$5 + 10CHF = $10(환율이 2:1일 경우)
(완료) $5 x 2 = $10
* (진행) amount를 private으로 만들기
(완료) Dollar 부작용?
Money 반올림?
(완료) equals()
hashCode()
Equal null
Equal object
```

동치성(equality)문제를 정의했음. 이를 이용하여 테스트가 조금 더 많은 이야기를 해줄 수 있도록 만들기.  
개념적으로 Dollar.times() 연산은 호출을 받은 객체의 값에 인자로 받은 곱수만큼 곱한 값을 갖는 Dollar를 반환해야 함.  
하지만 테스트는 그렇지 않음.  

product.amount 와 10 으로 비교하는데 이를 Dollar 로 비교 할 것임  

```java
assertThat(product.amount).isEqualTo(10);
```
를 
```java
assertThat(product).isEqualTo(new Dollar(10));
```

```java
assertThat(product.amount).isEqualTo(15);
```

를
```java
assertThat(product).isEqualTo(new Dollar(15));
```

임시 변수인 product 는 쓸모 없음. 인라인 시키자.
```java
    Dollar product = five.times(2);
    assertThat(product).isEqualTo(new Dollar(10));
    product = five.times(3);
    assertThat(product).isEqualTo(new Dollar(15));

```
를
```java
    assertThat(five.times(2)).isEqualTo(new Dollar(10));
    assertThat(five.times(3)).isEqualTo(new Dollar(15));
```

Dollar 의 amount 를 private 로 바꿀 수 있음.
```java
public int amount;
```
를
```java
private int amount;
```

TODO
```
(완료) amount를 private으로 만들기
```

할일 하나 했지만, 위험한 상황을 만들었다  
만약 동치성 테스트가 동치성에 대한 코드가 정확히 작동한다는 것을 검증하는 데 실패한다면, 곱하기 테스트 역시 곱하기에 대한 코드가 정확하게 작동한다는 것을 검증하는 데 실패하게 된다.  
이것은 TDD를 하면서 적극적으로 관리해야 할 위험 요소  
우리는 완벽함을 위해 노력하지는 않는다.
* 조금 늬앙스가 이상함. "우리는 완벽을 추구하지 않는다". 가 나을듯
* 원문: We aren’t striving for perfection.
모든 것을 코드와 테스트의 두 가지 방법으로 말하면서 우리는 자신감을 갖고 앞으로 나아갈 수 있는 결함을 줄이기를 희망한다.
* By saying everything two ways, as both code and tests, we hope to reduce our defects enough to move forward with confidence.  



검토
* (X)오직 테스트를 향상시키기 위해서만 개발된 기능을 사용했다. (번역이 이상함)
  * 테스트를 향상시키기 위해 좀 전에 개발한 기능을 사용했다.
* 두 테스트가 동시에 실패하면 망한다는 점을 인식했다.
* 위험 요소가 있음에도 계속 진행했다.
* 테스트와 코드 사이의 결합도를 낮추기 위해, 테스트하는 객체의 새기능을 사용했다.

Reviewing, we:
* Used functionality just developed to improve a test
* Noticed that if two tests fail at once we're sunk
* Proceeded in spite of the risk
* Used new functionality in the object under test to reduce coupling between the tests and the code