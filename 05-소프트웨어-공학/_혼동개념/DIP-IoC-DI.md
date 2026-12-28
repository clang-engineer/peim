# DIP · IoC · DI

## 1. 왜 구분하는가?

- DIP(Dependency Inversion Principle): 코드가 무엇에 의존하는가?
- IoC(Inversion of Control): 객체 생성·실행 등의 제어권을 누가 가지는가?
- DI(Dependency Injection): 필요한 의존 객체를 어떻게 공급하는가?

## 2. 전체 구조

```text
DIP — 설계 원칙
└─ 고수준 정책·저수준 구현 → 추상화에 의존

IoC — 제어권 역전
├─ DI → 의존 객체를 외부에서 공급
├─ Dependency Lookup → 외부 관리 객체 조회
└─ Callback / Template Method → 실행 흐름 제어권 역전
```

DI는 IoC의 한 형태이며 DIP 실현에 활용할 수 있다.

## 3. 비교

| 구분 | DIP | IoC | DI |
|---|---|---|---|
| 대상 | 코드 의존 관계 | 제어권 | 의존 객체 공급 |
| 핵심 | 추상화 의존 | 외부에 제어 위임 | 외부에서 객체 전달 |
| 성격 | 설계 원칙 | 제어 방식 | 구현 기법 |

## 4. 동작과 독립성

```text
직접 의존: SearchService → ElasticSearch
DIP 적용: SearchService → SearchEngine ← ElasticSearch
                           (Interface)
```

```java
class SearchService {
    private final SearchEngine engine;

    SearchService(SearchEngine engine) {
        this.engine = engine;
    }
}

// 외부에서 생성·공급 (수동 DI)
new SearchService(new ElasticSearch());
```

- DI는 컨테이너 없이도 가능하다. Spring은 객체 생성·관리·주입을 자동화한다.
- 구체 타입 ElasticSearch를 생성자로 주입해도 DI이지만, DIP를 보장하지 않는다.
- DIP를 적용해도 객체 공급에 반드시 DI를 사용할 필요는 없다.
- 프레임워크가 Controller를 호출하는 것도 IoC이며, 그 호출 자체는 DI가 아니다.

### Bridge와의 차이

```text
DIP    → 의존 대상 (추상화)
DI     → 공급 방식 (외부 주입)
Bridge → 설계 구조 (독립적인 두 변화축)
```

예: Report 계층(통계·연구)과 Renderer 계층(PDF·Excel)을 분리하고 객체 참조로 조합한다. Renderer를 생성자로 주입하면 DI도 사용한 것이다. DI 자체가 Bridge는 아니며 Bridge에 DI가 필수인 것도 아니다.

→ [Bridge 상세 구조](../_보충학습/디자인-패턴/02-구조-패턴.md#26-bridge--독립적으로-변하는-두-축을-분리한다)

## 5. 백지복습

- DIP와 IoC에서 각각 무엇이 역전되는가?
- DI와 IoC의 관계는 무엇인가?
- DI를 사용해도 DIP를 위반할 수 있는가?
- 컨테이너 없이 DI를 구현할 수 있는가?
- DI 이외의 IoC 사례는 무엇인가?
- DI를 이용한 일반적인 객체 합성과 Bridge의 구분 기준은?

## 6. 핵심 기억 공식

**DIP = 의존 대상 / IoC = 제어 주체 / DI = 공급 방식**

→ [아키텍처·설계](../02-아키텍처와-설계.md#1-설계-원칙)
