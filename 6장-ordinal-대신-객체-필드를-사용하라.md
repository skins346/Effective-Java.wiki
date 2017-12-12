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

