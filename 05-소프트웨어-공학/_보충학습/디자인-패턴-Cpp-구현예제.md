# 디자인 패턴 C++ 구현 예제

[디자인 패턴 세부지도](../02-아키텍처와-설계.md#2-설계-해법)의 구현 보충학습이다. 핵심 의도·클래스 관계·동작은 정규 지도에서 복습하고, 아래 C++17 예제는 구현 원리 확인이 필요할 때만 본다.

## 0. 전체 구조

```text
GoF 구현 예제
├─ 생성(5) → Factory Method / Abstract Factory / Builder / Prototype / Singleton
├─ 구조(7) → Adapter / Facade / Decorator / Proxy / Composite / Bridge / Flyweight
└─ 행위(11) → Strategy / State / Template Method / Observer / Mediator / Command
             Memento / Chain of Responsibility / Iterator / Visitor / Interpreter
```

## 생성 패턴 — GoF 5개

### Factory Method — 생성할 객체 종류를 하위 Class에 위임한다

공통 주문 흐름은 유지하고 생성할 피자만 하위 매장이 결정한다.

```cpp
#include <memory>
#include <string>
struct Pizza {
    virtual ~Pizza() = default;
    virtual std::string name() const = 0;
};
struct CheesePizza : Pizza {
    std::string name() const override { return "치즈 피자"; }
};
struct PizzaStore {
    virtual ~PizzaStore() = default;
    std::string order() const { return createPizza()->name(); }
protected:
    virtual std::unique_ptr<Pizza> createPizza() const = 0;
};
struct CheeseStore : PizzaStore {
    std::unique_ptr<Pizza> createPizza() const override {
        return std::make_unique<CheesePizza>();
    }
};
// CheeseStore{}.order() → "치즈 피자"
```

### Abstract Factory — 관련 객체 제품군을 일관되게 생성한다

Factory 구현을 바꾸면 서로 어울리는 제품군이 함께 바뀐다.

```cpp
#include <memory>
#include <string>
struct Chair {
    virtual ~Chair() = default;
    virtual std::string style() const = 0;
};
struct Desk {
    virtual ~Desk() = default;
    virtual std::string style() const = 0;
};
struct ModernChair : Chair {
    std::string style() const override { return "모던 의자"; }
};
struct ModernDesk : Desk {
    std::string style() const override { return "모던 책상"; }
};
struct FurnitureFactory {
    virtual ~FurnitureFactory() = default;
    virtual std::unique_ptr<Chair> chair() const = 0;
    virtual std::unique_ptr<Desk> desk() const = 0;
};
struct ModernFactory : FurnitureFactory {
    std::unique_ptr<Chair> chair() const override {
        return std::make_unique<ModernChair>();
    }
    std::unique_ptr<Desk> desk() const override {
        return std::make_unique<ModernDesk>();
    }
};
// ModernFactory f; f.chair()->style(), f.desk()->style()
```

### Builder — 복잡한 생성 절차를 분리한다

옵션을 단계적으로 설정한 뒤 완성한다.

```cpp
#include <utility>
#include <string>
struct Burger {
    std::string bun = "기본빵";
    bool cheese = false;
    bool sauce = false;
};
class BurgerBuilder {
    Burger burger;
public:
    BurgerBuilder& bun(std::string value) {
        burger.bun = std::move(value); return *this;
    }
    BurgerBuilder& addCheese() { burger.cheese = true; return *this; }
    BurgerBuilder& addSauce() { burger.sauce = true; return *this; }
    Burger build() const { return burger; }
};
// Burger order = BurgerBuilder{}.bun("통밀빵").addCheese().build();
```

### Prototype — 기존 객체를 복제해 만든다

Client는 구체 문서 타입을 몰라도 원형에 복제를 요청한다.

```cpp
#include <utility>
#include <memory>
#include <string>
struct Document {
    virtual ~Document() = default;
    virtual std::unique_ptr<Document> clone() const = 0;
    virtual std::string title() const = 0;
};
struct Resume : Document {
    std::string name;
    explicit Resume(std::string n) : name(std::move(n)) {}
    std::unique_ptr<Document> clone() const override {
        return std::make_unique<Resume>(*this);
    }
    std::string title() const override { return name; }
};
std::unique_ptr<Document> duplicate(const Document& original) {
    return original.clone();
}
// Resume original{"이력서"}; auto copy = duplicate(original);
```

### Singleton — Instance를 하나로 제한한다

함수 내부 정적 객체로 단일 인스턴스를 제공한다.

```cpp
struct Config {
    static Config& instance() {
        static Config value; // C++11 이후 초기화는 thread-safe
        return value;
    }
    Config(const Config&) = delete;
    Config& operator=(const Config&) = delete;
private:
    Config() = default;
};
// Config& a = Config::instance();
// Config& b = Config::instance(); // &a == &b
```

## 구조 패턴 — GoF 7개

### Adapter — Interface 모양을 변환한다

`PowerPort`를 기대하는 Client는 기존 `ForeignPlug`의 메서드를 몰라도 된다.

```cpp
#include <iostream>
struct PowerPort {
    virtual ~PowerPort() = default;
    virtual void plugIn() = 0;
};
struct ForeignPlug {
    void connectForeign() { std::cout << "전원 연결\n"; }
};
struct PlugAdapter : PowerPort {
    ForeignPlug& plug; // 기존 객체를 소유하지 않음
    explicit PlugAdapter(ForeignPlug& p) : plug(p) {}
    void plugIn() override { plug.connectForeign(); }
};
void useOutlet(PowerPort& port) { port.plugIn(); }

// ForeignPlug foreign;
// PlugAdapter adapter{foreign};
// useOutlet(adapter); // "전원 연결"
```

### Facade — 복잡한 Subsystem 앞을 단순화한다

손님은 하위 서비스의 호출 순서를 몰라도 프런트 한 곳에 요청한다.

```cpp
#include <iostream>
struct Cleaning {
    void request() { std::cout << "청소 요청\n"; }
};
struct Restaurant {
    void reserve() { std::cout << "식당 예약\n"; }
};
struct TaxiService {
    void call() { std::cout << "택시 호출\n"; }
};
struct FrontDesk {
    Cleaning& cleaning;
    Restaurant& restaurant;
    TaxiService& taxi;
    FrontDesk(Cleaning& c, Restaurant& r, TaxiService& t)
        : cleaning(c), restaurant(r), taxi(t) {}
    void arrangeStay() {
        cleaning.request();
        restaurant.reserve();
        taxi.call();
    }
};
// Cleaning c; Restaurant r; TaxiService t;
// FrontDesk front{c, r, t};
// front.arrangeStay();
```

### Decorator — 같은 Interface로 기능을 덧붙인다

`unique_ptr<Beverage>`가 감싸는 객체의 소유 관계를 표현한다.

```cpp
#include <memory>
#include <utility>

struct Beverage {
    virtual ~Beverage() = default;
    virtual int price() const = 0;
};
struct Coffee : Beverage {
    int price() const override { return 3000; }
};
struct MilkDecorator : Beverage {
    std::unique_ptr<Beverage> inner;
    explicit MilkDecorator(std::unique_ptr<Beverage> b)
        : inner(std::move(b)) {}
    int price() const override { return inner->price() + 500; }
};
struct SyrupDecorator : Beverage {
    std::unique_ptr<Beverage> inner;
    explicit SyrupDecorator(std::unique_ptr<Beverage> b)
        : inner(std::move(b)) {}
    int price() const override { return inner->price() + 300; }
};

// auto order = std::make_unique<SyrupDecorator>(
//     std::make_unique<MilkDecorator>(std::make_unique<Coffee>()));
// order->price() == 3800
```

### Proxy — 실제 객체 앞에서 접근을 통제한다

Proxy가 같은 Interface로 요청을 받아 접근을 통제한다.

```cpp
#include <memory>
#include <string>
struct Door {
    virtual ~Door() = default;
    virtual std::string enter() const = 0;
};
struct RealDoor : Door {
    std::string enter() const override { return "입장"; }
};
struct GuardProxy : Door {
    std::unique_ptr<Door> target = std::make_unique<RealDoor>();
    bool allowed;
    explicit GuardProxy(bool ok) : allowed(ok) {}
    std::string enter() const override {
        return allowed ? target->enter() : "출입 거부";
    }
};
// GuardProxy{false}.enter() → "출입 거부"
```

### Composite — 부분과 전체를 같은 방식으로 다룬다

파일과 폴더가 같은 `size()` Interface를 제공한다.

```cpp
#include <utility>
#include <memory>
#include <vector>
struct Item {
    virtual ~Item() = default;
    virtual int size() const = 0;
};
struct File : Item {
    int mb;
    explicit File(int n) : mb(n) {}
    int size() const override { return mb; }
};
struct Folder : Item {
    std::vector<std::unique_ptr<Item>> children;
    void add(std::unique_ptr<Item> item) {
        children.push_back(std::move(item));
    }
    int size() const override {
        int total = 0;
        for (const auto& child : children) total += child->size();
        return total;
    }
};
// Folder root; root.add(std::make_unique<File>(3));
// root.add(std::make_unique<File>(7)); // root.size() == 10
```

### Bridge — 독립적으로 변하는 두 축을 분리한다

리모컨 계층과 TV 구현 계층을 객체 참조로 분리한다.

```cpp
#include <iostream>
struct Device {
    virtual ~Device() = default;
    virtual void powerOn() = 0;
};
struct TV : Device {
    void powerOn() override { std::cout << "TV 켜짐\n"; }
};
struct Remote {
    Device& device; // 소유하지 않는 참조
    explicit Remote(Device& d) : device(d) {}
    virtual ~Remote() = default;
    void on() { device.powerOn(); }
};
struct AdvancedRemote : Remote {
    using Remote::Remote;
    void quickOn() { on(); }
};
// TV tv; AdvancedRemote remote{tv}; remote.quickOn();
```

### Flyweight — 반복되는 공통 상태를 공유한다

각 핀은 좌표만 따로 갖고 아이콘 객체는 공유한다.

```cpp
#include <utility>
#include <memory>
#include <string>
struct Icon {
    std::string image;
    explicit Icon(std::string s) : image(std::move(s)) {}
};
struct Pin {
    int x, y; // 개별 상태
    std::shared_ptr<const Icon> icon; // 공유 상태
};
auto cafeIcon = std::make_shared<const Icon>("cafe.png");
Pin a{10, 20, cafeIcon};
Pin b{40, 80, cafeIcon};
// a.icon == b.icon
```

## 행위 패턴 — GoF 11개

### Strategy — 알고리즘을 교체 가능하게 만든다

경로 계산을 Strategy 객체에 위임해 교체한다.

```cpp
#include <string>
struct RouteStrategy {
    virtual ~RouteStrategy() = default;
    virtual std::string route() const = 0;
};
struct WalkRoute : RouteStrategy {
    std::string route() const override { return "도보 경로"; }
};
struct CarRoute : RouteStrategy {
    std::string route() const override { return "자동차 경로"; }
};
struct Navigator {
    const RouteStrategy& strategy; // 소유하지 않는 참조
    explicit Navigator(const RouteStrategy& s) : strategy(s) {}
    std::string guide() const { return strategy.route(); }
};
// WalkRoute walk; Navigator nav{walk}; nav.guide() → "도보 경로"
```

### State — 상태에 따른 행동과 전이를 객체로 분리한다

State가 동작 결과를 반환하고 Context가 그 결과에 따라 상태를 전환한다. 현재 State의 메서드가 실행 중일 때 자기 객체를 파괴하지 않도록 전이 시점을 분리한 간략 예시다.

```cpp
#include <memory>
#include <string>
struct VendingMachine;
struct State {
    virtual ~State() = default;
    virtual std::string press(VendingMachine& m) = 0;
};
struct Idle : State {
    std::string press(VendingMachine&) override { return "동전을 넣으세요"; }
};
struct Paid : State {
    std::string press(VendingMachine& m) override;
};
struct VendingMachine {
    std::unique_ptr<State> state = std::make_unique<Idle>();
    void insertCoin() { state = std::make_unique<Paid>(); }
    std::string press() {
        auto result = state->press(*this);
        if (result == "상품 배출") state = std::make_unique<Idle>();
        return result;
    }
};
inline std::string Paid::press(VendingMachine&) {
    return "상품 배출"; // 호출이 끝난 뒤 Context가 Idle로 전이
}
// VendingMachine m; m.insertCoin(); m.press() → "상품 배출"
```

### Template Method — 알고리즘 골격을 고정하고 일부 단계를 확장한다

상위 클래스가 조리 순서를 고정하고 하위 클래스가 일부 단계를 구현한다.

```cpp
#include <iostream>
struct Ramen {
    virtual ~Ramen() = default;
    void cook() { boilWater(); addIngredients(); serve(); }
protected:
    void boilWater() { std::cout << "물 끓이기\n"; }
    virtual void addIngredients() = 0;
    void serve() { std::cout << "완성\n"; }
};
struct CheeseRamen : Ramen {
    void addIngredients() override { std::cout << "면과 치즈\n"; }
};
// CheeseRamen{}.cook();
```

### Observer — 상태 변화를 다수 구독자에게 알린다

채널은 Subscriber Interface만 알고 모든 구독자에게 통지한다.

```cpp
#include <string>
#include <vector>
#include <iostream>
struct Subscriber {
    virtual ~Subscriber() = default;
    virtual void update(const std::string& title) = 0;
};
struct Viewer : Subscriber {
    void update(const std::string& title) override {
        std::cout << "새 영상: " << title << '\n';
    }
};
struct Channel {
    std::vector<Subscriber*> subscribers; // 비소유 포인터; 구독자 수명 보장 필요
    void subscribe(Subscriber& s) { subscribers.push_back(&s); }
    void upload(const std::string& title) {
        for (auto* s : subscribers) s->update(title);
    }
};
// Viewer v; Channel c; c.subscribe(v); c.upload("여행 브이로그");
// 실제 구현에서는 unsubscribe 및 구독자 파괴 시 안전성 처리 필요
```

### Mediator — 다대다 통신을 중앙 조정한다

Checkbox가 직접 SubmitButton을 조작하지 않고 Form에 상태 변경을 알린다.

```cpp
#include <string>
struct SubmitButton {
    bool enabled = false;
};
struct Form {
    SubmitButton& submit;
    explicit Form(SubmitButton& b) : submit(b) {}
    void agreementChanged(bool checked) { submit.enabled = checked; }
};
struct Checkbox {
    Form& mediator;
    explicit Checkbox(Form& f) : mediator(f) {}
    void click(bool checked) { mediator.agreementChanged(checked); }
};
// SubmitButton button; Form form{button}; Checkbox check{form};
// check.click(true); // button.enabled == true
```

### Command — 요청 자체를 객체로 만든다

버튼이 전등을 직접 몰라도 Command를 실행한다.

```cpp
#include <memory>
struct Light { bool on = false; void turnOn() { on = true; } };
struct Command {
    virtual ~Command() = default;
    virtual void execute() = 0;
};
struct LightOn : Command {
    Light& light;
    explicit LightOn(Light& l) : light(l) {}
    void execute() override { light.turnOn(); }
};
struct RemoteButton {
    Command& command;
    explicit RemoteButton(Command& c) : command(c) {}
    void press() { command.execute(); }
};
// Light light; LightOn cmd{light};
// RemoteButton button{cmd}; button.press(); // light.on == true
```

### Memento — 이전 상태를 Snapshot으로 보존한다

상태를 Snapshot으로 저장했다가 복원한다.

```cpp
#include <string>
struct Editor {
    struct Snapshot { std::string text; };
    std::string text;
    Snapshot save() const { return {text}; }
    void restore(const Snapshot& old) { text = old.text; }
};
// Editor editor; editor.text = "초안";
// auto before = editor.save();
// editor.text = "수정"; editor.restore(before);
// editor.text == "초안"
```

### Chain of Responsibility — 처리자를 사슬로 연결한다

처리할 수 없으면 다음 Handler로 넘긴다.

```cpp
#include <string>
struct Handler {
    Handler* next = nullptr; // 비소유 참조
    virtual ~Handler() = default;
    virtual std::string handle(int level) {
        return next ? next->handle(level) : "처리 불가";
    }
};
struct Staff : Handler {
    std::string handle(int level) override {
        return level <= 1 ? "상담원 처리" : Handler::handle(level);
    }
};
struct Manager : Handler {
    std::string handle(int level) override {
        return "관리자 처리";
    }
};
// Staff staff; Manager manager; staff.next = &manager;
// staff.handle(2) → "관리자 처리"
```

### Iterator — 순회 방법을 Collection에서 분리한다

Collection 내부 표현 대신 Iterator로 순회한다.

```cpp
#include <iostream>
#include <vector>
std::vector<int> playlist{101, 102, 103};
for (auto it = playlist.begin(); it != playlist.end(); ++it) {
    std::cout << *it << '\n';
}
```

### Visitor — 구조와 연산의 변화축을 분리한다

도형 클래스에 새 연산을 추가하지 않고 Visitor가 처리한다.

```cpp
struct Circle;
struct Square;
struct Visitor {
    virtual ~Visitor() = default;
    virtual void visit(const Circle&) = 0;
    virtual void visit(const Square&) = 0;
};
struct Shape {
    virtual ~Shape() = default;
    virtual void accept(Visitor&) const = 0;
};
struct Circle : Shape {
    void accept(Visitor& v) const override { v.visit(*this); }
};
struct Square : Shape {
    void accept(Visitor& v) const override { v.visit(*this); }
};
struct PrintVisitor : Visitor {
    void visit(const Circle&) override {}
    void visit(const Square&) override {}
};
// Circle c; PrintVisitor printer; c.accept(printer);
```

### Interpreter — 간단한 문법 규칙을 객체 구조로 표현한다

작은 수식을 Expression 객체의 트리로 해석한다.

```cpp
#include <utility>
#include <memory>
struct Expr {
    virtual ~Expr() = default;
    virtual int eval() const = 0;
};
struct Number : Expr {
    int value;
    explicit Number(int n) : value(n) {}
    int eval() const override { return value; }
};
struct Add : Expr {
    std::unique_ptr<Expr> left, right;
    Add(std::unique_ptr<Expr> a, std::unique_ptr<Expr> b)
        : left(std::move(a)), right(std::move(b)) {}
    int eval() const override { return left->eval() + right->eval(); }
};
// Add{std::make_unique<Number>(2), std::make_unique<Number>(3)}.eval() == 5
```
