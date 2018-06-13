Welcome to the tdd-study wiki!

## 4장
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

Dollar.java 의 amount 를 private 로
```
public int amount;
```
```
private int amount;
```