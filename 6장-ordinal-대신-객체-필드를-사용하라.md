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
- BasicOperation은 enum 자료형이라 계승할 수 없지만 Operation은 인터페이스라 확장이 가능하다.
- 새로 만든 연산들은 기존 연산들이 쓰였던 곳에는 어디든 사용할 수 있다.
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
----

- 한정적 자료형 토큰을 사용한 확장된 Enum자료형의 사용 예
```java
public class EnumTest {
    public static void main(String[] args) {
        double x = Double.parseDouble(args[0]);
        double y = Double.parseDouble(args[1]);
        test(ExtendedOperation.class, x, y);
    }
    private static <T extends Enum<T> & Operation> void test(
            Class<T> opSet, double x, double y) {
        for(Operation op : opSet.getEnumConstants()) {
            System.out.printf("%f %s %f = %f%n"
                    ,x, op, y, op.apply(x, y));
        }
    }
}
/* 실행 결과(x = 2, y = 4)
2.000000 ^ 4.000000 = 16.000000
2.000000 % 4.000000 = 2.000000
*/
```
----

- 한정적 와일드카드 자료형을 사용한 확장된 Enum자료형의 사용 예
```java
public class EnumTest {
    public static void main(String[] args) {
        double x = Double.parseDouble(args[0]);
        double y = Double.parseDouble(args[1]);
        test(Arrays.asList(ExtendedOperation.values()), x, y);
    }
    private static void test(Collection<? extends Operation> opSet, double x, double y) {
        for(Operation op : opSet) {
            System.out.printf("%f %s %f = %f%n", x, op, y, op.apply(x, y));
        }
    }
}
/* 실행 결과(x = 2, y = 4)
2.000000 ^ 4.000000 = 16.000000
2.000000 % 4.000000 = 2.000000
*/
```
- 결론<br>
계승 가능 enum자료형은 만들 수 없으나, 인터페이스를 만들고 그 인터페이스를 구현하는 기본 enum 자료형을 만들면 계승 가능 enum 자료형을 흉내 낼 수 있다.<br>

# 규칙 35 작명 패턴 대신 어노테이션을 사용하라

# 규칙 36 Override 어노테이션은 일관되게 사용하라
- 상위 자료형에 선언된 메서드 재정의 시 Override어노테이션을 붙이면 많은 오류를 막을 수 있다.
- 비 abstract클래스에서 상위 클래스의 abstract메서드 재정의시 Override어노테이션을 붙이지 않아도 된다.

# 규칙 37 자료형을 정의할 때 표식 인터페이스를 사용하라
**표식 인터페이스란**
- 아무런 메서드도 선언하지 않는 인터페이스
- 해당 인터페이스를 구현한 클래스는 어떠한 속성을 만족한다는 사실을 명시
- ex. java.io.Serializable
```java
public interface Serializable {
}
```
----
**표식 인터페이스 vs 표식 어노테이션**
- 아래 내용에서 (+), (-)의  의미
- 표식 인터페이스의 장점:(+)
- 표식 인터페이스의 단점:(-)
1. (+) interface는 자료형, annotation은 그렇지 않다
- 에러를 컴파일 시점에 확인 가능 (checkedException)
- ex. java.io.ObjectOutputStream
```java
public final void writeObject(Object obj) throws IOException {
  if (enableOverride) {
      writeObjectOverride(obj);
      return;
  }
  try {
      writeObject0(obj, false);
  } catch (IOException ex) {
      if (depth == 0) {
          writeFatalException(ex);
      }
      throw ex;
  }
}
```
2. (+) 적용 범위를 좀 더 세밀하게 지정 가능
- 특정 인터페이스를 구현한 클래스만 표시하고 싶을 때
- 해당 인터페이스를 구현했는지만 확인하면 됨

3. (-) 한 번 구현 후, 새로운 메서드 추가가 어려움
- 인터페이스라는 것이 public으로 공개가 되고 나면 수정이 거의 어려움 (규칙 18)

----
**결론**
- 상황에 맞게 표식 어노테이션, 표식 인터페이스를 적절히 사용해~

# 규칙 38

# 규칙 39