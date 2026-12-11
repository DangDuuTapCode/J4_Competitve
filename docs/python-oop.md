# Python OOP — Lập trình hướng đối tượng

> Tài liệu bổ sung cho J4_Competitve. Mục tiêu: hiểu mô hình đối tượng, viết class có trách nhiệm rõ ràng, tái sử dụng code và biết khi nào OOP hữu ích trong bài toán thực tế.
>
> **Phiên bản:** Python 3.10+.
>
> **English edition:** [Python Object-Oriented Programming](python-oop.en.md) — bản dịch đầy đủ với thuật ngữ OOP tiếng Anh.

## Mục lục

1. [Tổng quan OOP](#1-tổng-quan-oop)
2. [Class, object, attribute, method, self](#2-class-object-attribute-method-self)
3. [Khởi tạo và vòng đời object](#3-khởi-tạo-và-vòng-đời-object)
4. [Instance attribute và class attribute](#4-instance-attribute-và-class-attribute)
5. [Encapsulation, public/protected/private và property](#5-encapsulation-publicprotectedprivate-và-property)
6. [Inheritance, overriding và super](#6-inheritance-overriding-và-super)
7. [Polymorphism và duck typing](#7-polymorphism-và-duck-typing)
8. [Abstraction và interface với ABC](#8-abstraction-và-interface-với-abc)
9. [Composition, aggregation và association](#9-composition-aggregation-và-association)
10. [Các loại method](#10-các-loại-method)
11. [Magic methods và operator overloading](#11-magic-methods-và-operator-overloading)
12. [Dataclasses](#12-dataclasses)
13. [Multiple inheritance và MRO](#13-multiple-inheritance-và-mro)
14. [Protocol và structural typing](#14-protocol-và-structural-typing)
15. [Generic class](#15-generic-class)
16. [Descriptor](#16-descriptor)
17. [Metaclass — kiến thức nâng cao](#17-metaclass--kiến-thức-nâng-cao)
18. [Nguyên tắc thiết kế OOP](#18-nguyên-tắc-thiết-kế-oop)
19. [Bài tập từ nguồn giáo dục chuẩn](#19-bài-tập-từ-nguồn-giáo-dục-chuẩn)
20. [Checklist tự đánh giá](#20-checklist-tự-đánh-giá)

---

## 1. Tổng quan OOP

**Object-Oriented Programming (OOP)** tổ chức chương trình quanh các object. Object kết hợp:
- **State (trạng thái):** dữ liệu lưu trong attributes.
- **Behavior (hành vi):** thao tác được mô tả bằng methods.
- **Identity (định danh):** hai object có thể có dữ liệu giống nhau nhưng vẫn là hai object khác nhau.

OOP không phải lúc nào cũng là lựa chọn tốt nhất. Với bài toán thuật toán ngắn, hàm và cấu trúc dữ liệu đơn giản thường dễ đọc hơn. OOP hữu ích khi dữ liệu và hành vi gắn với nhau, có nhiều thực thể hoặc cần mở rộng bằng các kiểu đối tượng khác nhau.

## 2. Class, object, attribute, method, self

- **Class:** bản thiết kế để tạo object.
- **Object/instance:** một thực thể được tạo từ class.
- **Attribute:** dữ liệu gắn với object hoặc class.
- **Method:** hàm được định nghĩa trong class.
- **self:** tham chiếu đến instance hiện tại; Python truyền nó tự động khi gọi instance method.

```python
class Student:
    def __init__(self, name, student_id):
        self.name = name
        self.student_id = student_id

    def introduce(self):
        return f"Xin chào, mình là {self.name} ({self.student_id})."


alice = Student("Alice", "S001")
bob = Student("Bob", "S002")
print(alice.introduce())
print(bob.name)
```

Kết quả:
```text
Xin chào, mình là Alice (S001).
Bob
```

**Lưu ý:** `Student` là class; `alice` và `bob` là hai instance độc lập. Không viết `introduce(alice)` trong cách gọi thông thường; dùng `alice.introduce()`.

## 3. Khởi tạo và vòng đời object

- `__new__(cls, ...)`: tạo instance; thường chỉ cần khi tùy biến quá trình tạo object.
- `__init__(self, ...)`: khởi tạo trạng thái sau khi object được tạo.
- `__del__(self)`: finalizer, không nên dùng để quản lý tài nguyên vì thời điểm gọi không được bảo đảm.
- Constructor thường được hiểu trong thực tế Python là quá trình gọi class để tạo object và khởi tạo nó.

```python
class BankAccount:
    def __init__(self, owner, opening_balance=0):
        if opening_balance < 0:
            raise ValueError("Số dư ban đầu không thể âm")
        self.owner = owner
        self.balance = opening_balance


account = BankAccount("An", 100)
print(account.owner, account.balance)
```

**Quy tắc:** kiểm tra dữ liệu đầu vào ngay lúc tạo object để object không rơi vào trạng thái không hợp lệ.

## 4. Instance attribute và class attribute

- **Instance attribute** thuộc về từng object: thường gán qua `self.x`.
- **Class attribute** được chia sẻ qua class: khai báo trực tiếp trong thân class.
- Không dùng mutable class attribute (list/dict/set) làm dữ liệu riêng cho từng instance.

```python
class Player:
    game = "Chess"                 # class attribute
    created = 0

    def __init__(self, name):
        self.name = name           # instance attribute
        Player.created += 1

p1 = Player("Linh")
p2 = Player("Minh")
p1.game = "Go"                    # tạo/ghi đè attribute trên riêng p1
print(p1.game, p2.game, Player.created)
```

Kết quả: `Go Chess 2`.

**Lỗi thường gặp:**
```python
class Bad:
    items = []  # tất cả instance dùng chung list này

class Good:
    def __init__(self):
        self.items = []  # mỗi instance có list riêng
```

## 5. Encapsulation, public/protected/private và property

**Encapsulation (đóng gói)** là gom dữ liệu và hành vi, đồng thời kiểm soát cách trạng thái bị thay đổi.

Python không có access modifier cứng như một số ngôn ngữ:
- `name`: public, dùng bình thường.
- `_name`: quy ước protected/internal, nên xem là chi tiết nội bộ.
- `__name`: name mangling thành `_ClassName__name`; không phải bảo mật tuyệt đối.

**Property** cho phép truy cập như attribute nhưng vẫn chạy logic kiểm tra.

```python
class Temperature:
    def __init__(self, celsius):
        self.celsius = celsius

    @property
    def celsius(self):
        return self.__celsius

    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("Nhiệt độ thấp hơn độ không tuyệt đối")
        self.__celsius = float(value)

    @property
    def fahrenheit(self):
        return self.celsius * 9 / 5 + 32


t = Temperature(25)
print(t.fahrenheit)
t.celsius = 30
```

Property phù hợp khi cần validate, tính giá trị dẫn xuất hoặc giữ API ổn định trong khi cách lưu dữ liệu thay đổi.

## 6. Inheritance, overriding và super

**Inheritance (kế thừa)** tạo class mới dựa trên class có sẵn. Dùng khi quan hệ thực sự là **is-a** (ví dụ Dog là Animal), không chỉ vì muốn tái sử dụng vài dòng code.

- **Overriding:** class con định nghĩa lại method của class cha.
- **super():** gọi implementation tiếp theo theo Method Resolution Order (MRO), không đơn giản chỉ là “gọi cha trực tiếp”.

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "..."


class Dog(Animal):
    def speak(self):               # overriding
        return "Gâu gâu"


class GuideDog(Dog):
    def __init__(self, name, owner):
        super().__init__(name)     # tái sử dụng khởi tạo của lớp trên
        self.owner = owner


dog = GuideDog("Milo", "Lan")
print(dog.name, dog.owner, dog.speak())
```

**Cảnh báo:** kế thừa sâu và nhiều tầng làm chương trình khó hiểu. Ưu tiên composition nếu quan hệ không phải “is-a”.

## 7. Polymorphism và duck typing

**Polymorphism (đa hình):** cùng một lời gọi hành vi có thể hoạt động với nhiều kiểu object.

**Duck typing:** không cần object thuộc một class cụ thể; chỉ cần nó cung cấp method/attribute mà đoạn code sử dụng.

```python
class EmailNotifier:
    def send(self, message):
        return f"Email: {message}"


class SMSNotifier:
    def send(self, message):
        return f"SMS: {message}"


def notify(channel, message):
    print(channel.send(message))


notify(EmailNotifier(), "Đơn hàng đã gửi")
notify(SMSNotifier(), "Mã OTP 123456")
```

Hàm `notify` không cần biết class cụ thể. Nó chỉ cần đối tượng có method `send`.

## 8. Abstraction và interface với ABC

**Abstraction (trừu tượng hóa)** tập trung vào điều người dùng cần biết, ẩn chi tiết triển khai. Python hỗ trợ abstract base class qua module `abc`.

```python
from abc import ABC, abstractmethod


class Shape(ABC):
    @abstractmethod
    def area(self):
        """Trả về diện tích."""
        raise NotImplementedError


class Rectangle(Shape):
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height


shape = Rectangle(3, 4)
print(shape.area())
```

Không thể tạo instance của `Shape` khi còn abstract method chưa được cài đặt. ABC hữu ích khi muốn ép các class con tuân theo một hợp đồng chung.

## 9. Composition, aggregation và association

Ba quan hệ thường gặp:
- **Association:** hai object biết hoặc sử dụng nhau.
- **Aggregation:** một object chứa/tham chiếu object khác nhưng object thành phần có thể sống độc lập.
- **Composition:** object toàn thể sở hữu vòng đời/thành phần; thành phần thường được tạo và quản lý bên trong.

Trong Python, đây chủ yếu là quy ước thiết kế, không phải các từ khóa ngôn ngữ riêng biệt.

```python
class Engine:
    def start(self):
        return "Engine started"


class Car:
    def __init__(self, engine):
        self.engine = engine       # composition/has-a trong ví dụ này

    def start(self):
        return self.engine.start()


car = Car(Engine())
print(car.start())
```

Ví dụ aggregation: `Team` nhận một danh sách `Player` đã tồn tại từ bên ngoài; player có thể tiếp tục tồn tại sau khi team bị xóa.

**Nguyên tắc:** ưu tiên “has-a” (composition) hơn “is-a” (inheritance) khi mô hình bài toán phù hợp.

## 10. Các loại method

| Loại | Cách khai báo | Tham số đầu tiên | Mục đích |
|---|---|---|---|
| Instance method | không decorator | `self` | thao tác trên instance |
| Class method | `@classmethod` | `cls` | thao tác với class, factory method |
| Static method | `@staticmethod` | không tự truyền | hàm tiện ích có liên quan về mặt logic |

```python
class User:
    user_count = 0

    def __init__(self, name):
        self.name = name
        User.user_count += 1

    def greet(self):                         # instance method
        return f"Hi, {self.name}"

    @classmethod
    def from_email(cls, email):              # class method / alternative constructor
        name = email.split("@")[0]
        return cls(name)

    @staticmethod
    def is_valid_email(email):               # static method
        return "@" in email and "." in email.split("@")[-1]


u = User.from_email("linh@example.com")
print(u.greet(), User.is_valid_email("a@b.com"))
```

## 11. Magic methods và operator overloading

Magic/dunder methods có tên dạng `__name__`, cho phép object tích hợp với cú pháp Python.

| Method | Vai trò |
|---|---|
| `__init__` | khởi tạo instance |
| `__repr__` | biểu diễn ưu tiên cho debug |
| `__str__` | biểu diễn thân thiện cho người dùng |
| `__len__` | hỗ trợ `len(obj)` |
| `__eq__` | toán tử `==` |
| `__lt__` | toán tử `<` |
| `__add__` | toán tử `+` |
| `__iter__`, `__next__` | giao thức iterator |
| `__contains__` | toán tử `in` |
| `__enter__`, `__exit__` | context manager |

```python
class Vector2D:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __repr__(self):
        return f"Vector2D({self.x}, {self.y})"

    def __add__(self, other):
        if not isinstance(other, Vector2D):
            return NotImplemented
        return Vector2D(self.x + other.x, self.y + other.y)

    def __eq__(self, other):
        if not isinstance(other, Vector2D):
            return NotImplemented
        return self.x == other.x and self.y == other.y


print(Vector2D(1, 2) + Vector2D(3, 4))
```

**Operator overloading** giúp cú pháp tự nhiên, nhưng không nên làm toán tử có ý nghĩa bất ngờ. Trả về `NotImplemented` khi không hỗ trợ kiểu toán hạng.

## 12. Dataclasses

`dataclasses` giảm boilerplate cho class chủ yếu lưu dữ liệu. `@dataclass` có thể tự sinh `__init__`, `__repr__`, so sánh (tùy cấu hình).

```python
from dataclasses import dataclass, field


@dataclass
class Course:
    name: str
    credits: int
    tags: list[str] = field(default_factory=list)


course = Course("Algorithms", 4)
course.tags.append("CS")
print(course)
```

Dùng `default_factory` cho list/dict/set mutable; không đặt `tags=[]` làm giá trị mặc định dùng chung.

## 13. Multiple inheritance và MRO

Python cho phép một class kế thừa nhiều class. Khi tra cứu method, Python dùng **MRO (Method Resolution Order)** — thứ tự tuyến tính hóa C3.

```python
class A:
    def who(self):
        return "A"


class B(A):
    def who(self):
        return "B -> " + super().who()


class C(A):
    def who(self):
        return "C -> " + super().who()


class D(B, C):
    pass


obj = D()
print(obj.who())
print([cls.__name__ for cls in D.mro()])
```

MRO giúp `super()` phối hợp nhiều class trong hệ kế thừa. Với mixin, giữ class nhỏ, trách nhiệm rõ và tránh xung đột tên method.

## 14. Protocol và structural typing

`typing.Protocol` mô tả một hợp đồng theo cấu trúc: class không cần kế thừa Protocol, miễn là có đủ method/attribute tương thích. Đây là kiểm tra kiểu tĩnh, không tự tạo kiểm tra runtime trừ khi cấu hình thêm.

```python
from typing import Protocol


class SupportsArea(Protocol):
    def area(self) -> float:
        ...


def print_area(shape: SupportsArea) -> None:
    print(shape.area())


class Circle:
    def __init__(self, radius: float):
        self.radius = radius

    def area(self) -> float:
        return 3.14159 * self.radius ** 2


print_area(Circle(2))
```

Protocol hữu ích khi muốn định nghĩa interface mà không buộc các class có quan hệ kế thừa.

## 15. Generic class

Generic cho phép viết class/hàm hoạt động với nhiều kiểu dữ liệu mà vẫn giữ thông tin kiểu cho công cụ type checker.

```python
from typing import Generic, TypeVar

T = TypeVar("T")


class Box(Generic[T]):
    def __init__(self, value: T):
        self.value = value

    def get(self) -> T:
        return self.value


number_box = Box[int](42)
text_box = Box[str]("hello")
print(number_box.get(), text_box.get())
```

Generic giúp API tái sử dụng và hỗ trợ autocomplete/type checking. Python vẫn là ngôn ngữ dynamic; type hints không tự xác thực dữ liệu lúc chạy.

## 16. Descriptor

Descriptor là object định nghĩa một hoặc nhiều method trong giao thức `__get__`, `__set__`, `__delete__`. Descriptor điều khiển cách attribute được truy cập; `property` cũng được xây dựng trên descriptor.

```python
class Positive:
    def __set_name__(self, owner, name):
        self.name = "_" + name

    def __get__(self, instance, owner=None):
        if instance is None:
            return self
        return getattr(instance, self.name)

    def __set__(self, instance, value):
        if value <= 0:
            raise ValueError("Giá trị phải dương")
        setattr(instance, self.name, value)


class Product:
    price = Positive()

    def __init__(self, price):
        self.price = price


item = Product(50)
print(item.price)
```

Descriptor phù hợp cho validation hoặc framework dùng lại logic quản lý attribute. Với ứng dụng thông thường, `property` thường đơn giản hơn.

## 17. Metaclass — kiến thức nâng cao

**Metaclass** là “class của class”; mặc định Python dùng `type` để tạo class. Metaclass có thể tùy biến quá trình tạo class, nhưng thường làm code khó hiểu.

```python
class UppercaseNames(type):
    def __new__(mcls, name, bases, namespace):
        renamed = {
            key.upper() if not key.startswith("__") else key: value
            for key, value in namespace.items()
        }
        return super().__new__(mcls, name, bases, renamed)


class Example(metaclass=UppercaseNames):
    value = 10


print(Example.VALUE)
```

Chỉ dùng metaclass khi decorator, class decorator, descriptor hoặc `__init_subclass__` không giải quyết được bài toán rõ ràng hơn.

## 18. Nguyên tắc thiết kế OOP

### SOLID

- **S — Single Responsibility:** một class nên có một lý do chính để thay đổi.
- **O — Open/Closed:** mở rộng hành vi mà hạn chế sửa code đã ổn định.
- **L — Liskov Substitution:** class con thay thế class cha mà không phá kỳ vọng của chương trình.
- **I — Interface Segregation:** interface nhỏ, đúng nhu cầu client.
- **D — Dependency Inversion:** phụ thuộc vào abstraction thay vì implementation cụ thể.

### Một số nguyên tắc thực tế

1. Một class không nên ôm quá nhiều trách nhiệm.
2. Ưu tiên composition hơn inheritance nếu quan hệ “is-a” không rõ.
3. Không tạo class chỉ để bọc một hàm đơn giản.
4. Giữ invariants: object luôn ở trạng thái hợp lệ.
5. Dùng exception phù hợp thay vì trả magic value.
6. Viết test cho hành vi công khai của class.
7. Dùng type hints để mô tả API, nhưng nhớ chúng không thay thế validation runtime.
8. Đừng lạm dụng getter/setter; Pythonic code có thể dùng attribute trực tiếp khi không cần logic kiểm soát.

## 19. Bài tập từ nguồn giáo dục chuẩn

Các bài dưới đây được liệt kê theo **tên bài và trang nguồn**, không sao chép nguyên văn đề. Mở nguồn để đọc đầy đủ yêu cầu, starter code, ví dụ và điều kiện chấm. Một số bài yêu cầu đăng nhập để nộp và xem điểm.

### University of Helsinki — Python Programming MOOC 2026

Nguồn do Agile Education Research group thuộc University of Helsinki xây dựng. Các Part 8–10 có bài tập OOP theo tiến trình từ class/object đến object references, encapsulation và class hierarchies. Danh sách dưới đây ghi tên bài theo trang học liệu gốc.

| Phần | Bài tập gốc | Kỹ năng |
|---|---|---|
| Part 8 — Objects and methods | The smallest average result; Row sums | làm quen object và method |
| Part 8 — Classes and objects | List of years; Shopping list | tạo và sử dụng object |
| Part 8 — Defining classes | Book; Three classes; Define class: Pet; The older book; Books of a genre | khai báo class, attributes |
| Part 8 — Defining methods | Decreasing counter; First and last name; Statistics on numbers | thiết kế method và trạng thái |
| Part 8 — More examples of classes | Stopwatch; Clock; LunchCard; Series | mô hình hóa object |
| Part 9 — Objects and references | The fastest car; Passing submissions; Baby Centre; LunchCard and PaymentTerminal; Comparing properties | tham chiếu object, truyền object |
| Part 9 — Objects as attributes | Pets; A box of presents; The shortest person in the room | composition và object lồng nhau |
| Part 9 — Encapsulation | Car; Recording; Weather station | đóng gói, getter/setter, bảo vệ invariant |
| Part 9 — Scope of methods | Service charge | phạm vi và loại method |
| Part 9 — Class attributes | Postcodes; List helper | class attribute |
| Part 9 — More examples with classes | Item, Suitcase and Cargo hold | composition và quản lý collection |
| Part 10 — Class hierarchies | Laptop computer; Game Museum; Areas; Word game | inheritance và overriding |
| Part 10 — Access modifiers | Supergroup; Secret magic potion | kiểm soát truy cập |
| Part 10 — OOP techniques | Money; Simple date; An iterable shopping list | thiết kế class và protocol |
| Part 10 — Larger application | Phone book expansion, version 1; Phone book expansion, version 2; CourseRecords | mở rộng ứng dụng hướng đối tượng |

- [Part 8 — Objects and classes](https://programming-26.mooc.fi/part-8/)
- [Part 9 — References, encapsulation and class attributes](https://programming-26.mooc.fi/part-9/)
- [Part 10 — Class hierarchies and OOP techniques](https://programming-26.mooc.fi/part-10/)
- [Danh sách bài tập toàn khóa](https://programming-26.mooc.fi/all-exercises/)

**Lộ trình làm bài đề xuất:** hoàn thành Part 8 trước, sau đó Part 9, rồi Part 10. Tự code từ starter template, chạy test ví dụ, bổ sung test biên và chỉ xem lời giải sau khi đã thử nghiêm túc. Trang bài tập gốc có thể yêu cầu đăng nhập để nộp bài hoặc xem điểm.

### Tài liệu tham khảo Python chính thức

- [The Python Tutorial — Classes](https://docs.python.org/3/tutorial/classes.html): class, instance, inheritance, private variables, class/instance variables.
- [Python Data Model](https://docs.python.org/3/reference/datamodel.html): special methods và object model.
- [The `abc` module](https://docs.python.org/3/library/abc.html): abstract base classes.
- [The `dataclasses` module](https://docs.python.org/3/library/dataclasses.html): dataclass decorator.
- [The `typing` module](https://docs.python.org/3/library/typing.html): Protocol, Generic và type hints.
- [Descriptor HowTo Guide](https://docs.python.org/3/howto/descriptor.html): descriptor protocol.

## 20. Checklist tự đánh giá

- [ ] Phân biệt class và instance.
- [ ] Giải thích được `self`, `__init__`, attribute và method.
- [ ] Phân biệt instance attribute và class attribute.
- [ ] Biết mutable class attribute gây lỗi chia sẻ trạng thái.
- [ ] Dùng property để validate dữ liệu.
- [ ] Giải thích inheritance, overriding và `super()`.
- [ ] Phân biệt polymorphism, duck typing và abstraction.
- [ ] Biết khi nào nên dùng ABC hoặc Protocol.
- [ ] Phân biệt composition với inheritance.
- [ ] Cài đặt được `__repr__`, `__eq__`, `__iter__` ở mức cơ bản.
- [ ] Biết dataclass và `default_factory`.
- [ ] Giải thích được MRO trong multiple inheritance.
- [ ] Nhận diện descriptor và metaclass; biết đây là kiến thức nâng cao.
- [ ] Thiết kế class có trách nhiệm rõ ràng và viết test cho public behavior.

---

## Tài liệu gốc

- University of Helsinki, Agile Education Research group, *Python Programming MOOC 2026*, Parts 8–10.
- Python Software Foundation, *The Python Tutorial* and *Python Language Reference*.
