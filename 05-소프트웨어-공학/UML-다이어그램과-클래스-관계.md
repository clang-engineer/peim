# UML 다이어그램과 클래스 관계

[아키텍처·설계](02-아키텍처와-설계.md)의 표현 축이다. UML은 모델링 언어이며 방법론이 아니다. 모델링은 필요한 구조·행위를 추상화해 소통·검증하는 활동이며, 구현 코드를 작성하는 프로그래밍과 목적이 다르다. 구성요소는 사물(Thing)·관계·다이어그램이다.

## 0. 전체 구조

```text
UML
├─ 구조 Diagram (7) → 무엇으로 구성되는가?
│  ├─ Class               → 타입·속성·Operation·관계
│  ├─ Object              → 특정 시점의 Instance
│  ├─ Package             → 요소의 묶음과 의존
│  ├─ Component           → 모듈·Interface
│  ├─ Composite Structure → 내부 구성·협력
│  ├─ Deployment          → Node·Artifact 배치
│  └─ Profile             → UML 확장·Stereotype
│
└─ 행위 Diagram (7) → 무엇을 어떻게 수행하는가?
   ├─ Use Case            → Actor와 시스템 기능
   ├─ Activity            → 작업 흐름·분기·병렬
   ├─ State Machine       → 상태·Event·Transition
   └─ Interaction (4)     → 요소 간 상호작용
      ├─ Sequence         → 시간 순서의 Message
      ├─ Communication    → 연결 중심의 Message
      ├─ Timing           → 시간에 따른 상태·값 변화
      └─ Interaction Overview → 상호작용 흐름의 조합
```

Interaction 4종은 행위 7종에 포함된다. UML은 총 14종이다.

## 1. 클래스 관계

```text
클래스 관계
├─ 타입·계약 → Generalization / Realization
├─ 구조적 연결 → Association
│  └─ 전체·부분 → Aggregation / Composition
└─ 사용·변경 영향 → Dependency
```
| 관계 | 의미 | 표기 |
|---|---|---|
| 일반화 | 상위·하위 타입 | 실선 + 빈 삼각형(상위) |
| 실체화 | 명세·인터페이스 구현 | 점선 + 빈 삼각형(명세) |
| 연관 | 인스턴스 연결 규칙 | 실선 |
| 집약 | 느슨한 전체·부분 | 빈 마름모(전체) |
| 합성 | 배타적 소속·강한 수명 관계 | 채운 마름모(전체) |
| 의존 | 사용·변경 영향 | 점선 + 열린 화살표 |

Generalization은 객체 생성과 무관한 타입 관계다. Association은 인스턴스 연결의 규칙을 클래스 수준에서 정의한다. Object Diagram은 특정 시점의 객체와 Link를 보여준다.

일반화·실체화 모두 다형성에 활용될 수 있다. is-a만으로 두 관계를 판별하지 않는다. 합성 부분은 동시에 둘 이상의 전체에 소속될 수 없다. 코드의 포인터·필드·상속 문법만으로 관계를 확정하지 않는다.

연관의 추가 표기: Multiplicity(객체 수), Navigability(탐색 방향), Role, Constraint. 실선의 열린 화살표는 탐색 방향이며, 화살표가 없다고 양방향을 보장하지 않는다. + public / - private / # protected.

```text
Animal ◁──── Dog           : 일반화
Payable ◁┄┄┄ Invoice       : 실체화
Customer 1 ─── 0..* Order  : 연관
Team ◇──── Member          : 집약
Order ◆──── OrderLine      : 합성
Service ┄┄> Printer        : 의존
```

→ 보충: [Java·C++ 관계 구현 예제](_보충학습/UML-클래스-관계-구현예제.md).

## 2. 행위 다이어그램

Use Case(행위자·기능), Activity(작업·분기·병렬), State Machine(상태·이벤트·전이), Interaction(메시지·상호작용)은 같은 기능을 다른 질문으로 표현한다. Class Diagram은 정적 타입 구조, Sequence는 실제 상호작용의 순서다.

## 3. ER/EER와의 경계

ER/EER는 데이터 의미·제약, UML Class Diagram은 객체 타입·속성·Operation·관계를 표현한다. Cardinality/Participation과 Multiplicity, Supertype/Subtype과 Generalization은 대응 관계이지 동일 언어는 아니다.

→ [ER·EER 모델과 표기법](../08-데이터베이스/_보충학습/ER-EER-모델과-표기법.md).
