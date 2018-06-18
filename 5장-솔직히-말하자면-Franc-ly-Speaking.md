## 5장. 솔직히 말하자면
Franc-ly Speaking

요약
* 첫번째 할일에 가기에는 멀다.
* Dollar 말고 Franc 도 추가 하자.
* 일단 복붙. 중복이 많이 생김.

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
* (진행) 5CHF x 2 = 10CHF
```

Dollar 테스트 복사한 후 Franc 에 맞게 수정
```java
    @Test
    public void testFrancMultiplication() {
        Dollar five = new Dollar(5);
        assertThat(five.times(2)).isEqualTo(new Dollar(10));
        assertThat(five.times(3)).isEqualTo(new Dollar(15));
    }
```

초록막대를 향해

Dollar 코드를 복사해서 Franc 만들기

처음 네 단계는 빨리 진행. 새 기능이 포함되더라도 잘 알고 있는 상태. 거기에 도달하기 위해서 어떤 죄든 저지를 수... (흠;)
```
1. 테스트 작성
2. 컴파일되게 하기.
3. 실패하는지 확인하기 위해 실행.
4. 실행하게 만듦.
5. 중복 제거.
```
(X) "켄트가 설계 어쩌구 하는 것은 모조리 중요하지 않다고 했다"  
아직 주기가 완전하지 않음. 다섯 번째 단계가 중요. 적절한 시기에 적절한 설계. 돌아가게 만들고, 올바르게 만들기


```java
public class Franc {
    private int amount;

    public Franc(int amount) {
        this.amount = amount;
    }

    public Franc times(int multiplier) {
        return new Franc(amount * multiplier);
    }

    public boolean equals(Object object) {
        Franc franc = (Franc)object;
        return amount == franc.amount;
    }
}
```

아무튼 5CHF x 2 = 10CHF 했음

TODO
```
(완료) 5CHF x 2 = 10CHF
(추가) Dollar/Franc 중복
(추가) 공용 equals
(추가) 공용 times
```

중복이 엄청나게 많아졌다. 다음 테스트 작성하기 전에 이것들을 제거해야 함.  
equals() 일반화하는 것부터 시작하자. 비록 두 가지 항목 추가했지만 한 가지는 지웠다.

검토 (Reviewing)
* 큰 테스트를 공략할 수 없다. 그래서 진전을 나타낼 수 있는 자그마한 테스트를 만들었다.
* 뻔뻔스럽게도 중복을 만들고 조금 고쳐서 테스트를 작성했다.
* 설상가상으로 모델 코드까지 도매금(wholesale)으로 복사하고 수정해서 테스트를 통과했다.
* 중복이 사라지기 전에는 집에 가지 않겠다고 약속했다. (헐...)

도매금: 물건을 낱개가 아니라 한꺼번에 사거나 팔 경우의 가격

Reviewing, we:
* Couldn't tackle a big test, so we invented a small test that represented progress
* Wrote the test by shamelessly duplicating and editing
* Even worse, made the test work by copying and editing model code wholesale
* Promised ourselves we wouldn't go home until the duplication was gone