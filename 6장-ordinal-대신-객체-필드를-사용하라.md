# 규칙 31 ordinal 대신 객체 필드를 사용하라
- ordinal 사용하면 유지보수 힘들다
- 새로운 상수를 추가하려면 바로 앞에 오는 상수보다 1커야함
```java
public enum Ensemble {
    SOLO, DUET, TRIO ...;

    public int numberOfMusicians() { return ordinal() + 1; }
}
```

**- 결론: enum 기반 자료구에서 사용할 목적이 아니면 ordinal 쓰지말고 객체 필드에 저장해라**

# 규칙 32

# 규칙 33

# 규칙 34 확장 가능한 enum을 만들어야 한다면 인터페이스를 이용하라

- enum 자료형은 계승을 할 수가 없다. 또한 계승은 바람직하지 않다.
- enum 자료형의 계승을 흉내낼 수 있다.

```java
// 인터페이스를 이용해 확장 가능하게 만든 enum 자료형
public interface Operation {
  double apply(double x, double y);
}

public enum BasicOperation implements Operation {
  PLUS("+") {
    public double apply(double x, double y) { return x+y; }  
  },
  MINUS("-") {
    public double apply(double x, double y) { return x-y; }
  },
  TIMES("*") {
    public double apply(double x, double y) { return x*y; }
  },
  DIVIDE("/") {
    public double apply(double x, double y) { return x/y; }
  };
  
  private final String symbol;
  BasicOperation(String symbol) {
    this.symbol = symbol;
  }
  @Override public String toString() {
    return symbol;
  }
}
```

```java
public enum ExtendedOperation implements Operation{
    EXP("^") {
        public double apply(double x, double y) {
            return Math.pow(x, y);
        }
    },
    REMAINDER("%") {
        public double apply(double x, double y) {
            return x % y;
        }
    };
    private final String symbol;

    ExtendedOperation(String symbol) {
        this.symbol = symbol;
    }

    @Override public String toString() {
        return symbol;
    }
}
```