[Csharp-README.patch](https://github.com/user-attachments/files/36067811/Csharp-README.patch)
From 973a67e220a64e9e3d924b05767a6a1325cfa47e Mon Sep 17 00:00:00 2001
From: ZemNyux <ZemNyux@users.noreply.github.com>
Date: Tue, 8 Dec 2026 23:05:04 +0000
Subject: [PATCH] =?UTF-8?q?docs:=20React-style=20README=20=E2=80=94=20?=
 =?UTF-8?q?=D0=BA=D0=B0=D1=80=D1=82=D0=B0=20=D0=BA=D1=83=D1=80=D1=81=D0=B0?=
 =?UTF-8?q?=20=D0=9E=D0=9E=D0=9F=20(=D0=BA=D0=BB=D0=B8=D0=BA=D0=B0=D0=B1?=
 =?UTF-8?q?=D0=B5=D0=BB=D1=8C=D0=BD=D1=8B=D0=B5=20=D0=BF=D0=B0=D0=BF=D0=BA?=
 =?UTF-8?q?=D0=B8,=20=D1=82=D0=B5=D0=BC=D1=8B=20=D1=83=D1=80=D0=BE=D0=BA?=
 =?UTF-8?q?=D0=BE=D0=B2=201=E2=80=9319,=20=D1=84=D0=B8=D0=BD=D0=B0=D0=BB?=
 =?UTF-8?q?=D1=8C=D0=BD=D1=8B=D0=B9=20=D0=BC=D0=B0=D0=B3=D0=B0=D0=B7=D0=B8?=
 =?UTF-8?q?=D0=BD,=20EF=20Core,=20WinForms)?=
MIME-Version: 1.0
Content-Type: text/plain; charset=UTF-8
Content-Transfer-Encoding: 8bit

---
 README.md | 129 +++++++++++++++++++++++++++++-------------------------
 1 file changed, 70 insertions(+), 59 deletions(-)

diff --git a/README.md b/README.md
index f66dc77..55de395 100644
--- a/README.md
+++ b/README.md
@@ -1,89 +1,100 @@
-🛒 Online Store Project
+# 🧠 Csharp — курс ООП в C# (19 уроков + финальный проект)
 
-Невеликий навчальний проєкт, що моделює роботу інтернет-магазину: управління товарами, кошиком, замовленням, користувачами та платіжними операціями. Проєкт демонструє принципи ООП, взаємодію між класами, роботу з інтерфейсами, композицією, агрегуванням та спадкуванням.
+![Language](https://img.shields.io/badge/language-C%23-purple) ![.NET](https://img.shields.io/badge/.NET-9.0%20%2F%2010.0-blue) ![IDE](https://img.shields.io/badge/IDE-Visual%20Studio%202022-5C2D91) ![Lessons](https://img.shields.io/badge/%D1%83%D1%80%D0%BE%D0%BA%D0%B8-1%E2%80%9319%20%D0%9E%D0%9E%D0%9F-orange) ![Topics](https://img.shields.io/badge/topics-OOP%20%C2%B7%20delegates%20%C2%B7%20events%20%C2%B7%20LINQ%20%C2%B7%20EF%20Core-green)
 
----
-
-📘 Опис проєкту
+Полный курс объектно-ориентированного программирования на C#: **от первого `Hello, World!` до LINQ и EF Core**. Каждый урок — отдельный консольный проект, а внутри `Program.cs` живёт двойная жизнь: рабочий код + подробный конспект в комментариях (иногда конспект длиннее кода в 10 раз 😄).
 
-У цьому проєкті реалізовано базову логіку інтернет-магазину:
+> 💡 **Как читать репозиторий:** таблица ниже — карта курса. Клик по названию урока открывает папку, клик по `Program.cs` — сам файл с конспектом.
 
-* додавання та видалення товарів у каталозі
-* робота з кошиком
-* створення та оформлення замовлень
-* система користувачів
-* опрацювання оплати
-* структура класів побудована за UML-діаграмою
+---
 
-Основна мета — продемонструвати структурованість, архітектурний підхід та чистий код на C#.
+## 📚 Уроки курса ООП (1–19)
+
+| Урок | Проект | Тема | Что несёт |
+|---|---|---|---|
+| 1 | [Console C#OOP1](Console%20C%23OOP1/) | 🎯 Первая программа | Точка входа `Main`, почему она `static`, `string[] args`, сниппет `cw` + TAB — и конспект «cout — нету, всё теперь на классах» |
+| 2 | [ConsoleApp C#OOP2](ConsoleApp%20C%23OOP2/) | 🖥️ Console API | Цвета фона/текста, `SetCursorPosition`, `Console.Title`; интерполяция `$"..."` vs формат `{0}` vs конкатенация; `name` — ссылка, а не объект; `CompareTo`, `#region` |
+| 3 | [Console C#OOP3](Console%20C%23OOP3/) | 🐱 Первый класс Cat | Приватные поля, сеттеры с проверками (лапы 1–8, иначе 4), `override ToString()`, `GetType().FullName`; чем C#-класс отличается от C++ (нет секций, модификатор перед каждым компонентом) |
+| 4 | [Console С#OOP4](Console%20%D0%A1%23OOP4/) | ⚙️ Параметры функций | Default- и named-параметры (включая живой пример «error!» при пропуске), гигантская таблица сниппетов VS 2022 для .NET 9, `Regex` |
+| ДЗ5 | [Console C#OOPdz5](Console%20C%23OOPdz5/) | 📝 ДЗ: класс Student | Два конструктора, свойства на каждое поле, массивы `credits[3]` / `courseWorks[2]` / `exams[3]`, `Average()` и `Show()` — «[Program.cs](Console%20C%23OOPdz5/Program.cs)» |
+| 6 | [Console С#OOP6](Console%20%D0%A1%23OOP6/) | 🚨 Свои исключения | Иерархия `StudentManagementException` → `InvalidGradeException` (свойство `InvalidValue`), `StudentNotFoundException`, `InvalidStudentDataException`, `GroupFullException`, `TransferFailedException` — исключения с данными |
+| 7 | [Console C#OOP7](Console%20C%23OOP7/) | 🚦 enum и switch | `DayOfWeek` → switch expression → украинский календарь занятий; светофор `State : short` с `ConsoleColor` (самый толстый конспект курса — 1141 строка) |
+| 8 | [ConsoleApp С#OOP8](ConsoleApp%20%D0%A1%23OOP8/) | 🔢 Индексаторы | `this[int]` и перегрузка `this[string]` (гэг: индекс «Олександр» → «Привіт!»), почему индексатор не может быть `static`, `value` — контекстное ключевое слово |
+| ДЗ8 | [ConsoleApp С#OOP8dz](ConsoleApp%20%D0%A1%23OOP8dz/) | 📝 ДЗ 8: Student v2 | Та же студент-система, но `List<int>` вместо массивов плюс полная иерархия исключений из урока 6 — двойной рефакторинг |
+| 9 | [ConsoleApp С#OOP9](ConsoleApp%20%D0%A1%23OOP9/) | 🧬 Доступ и приведение типов | `protected` / `protected internal` / `private protected` с разбором «кто видит и в какой сборке»; upcasting, downcasting, операторы `as` vs `is` |
+| 10 | [ConsoleApp C#OOP10](ConsoleApp%20C%23OOP10/) | 📊 IComparer + IEnumerable | `AverageGradeComparer` (бал, потом фамилия) и `FullNameComparer` внутри `Student`; `Group : IEnumerable<Student>` — свой класс под `foreach` |
+| 11 | [ConsoleApp С#OOP11](ConsoleApp%20%D0%A1%23OOP11/) | 📄 Чистый шаблон | Пустой «Hello, World!» — стартовая точка урока 11 (да, бывает и так 🙂) |
+| 12 | [ConsoleApp C#OOP12](ConsoleApp%20C%23OOP12/) | 🧱 SOLID + делегаты | Конспект low coupling / high cohesion («задача — не убрать связи, а ослабить»); делегат = тип-ссылка на метод, сравнение с указателями на функции из C++ |
+| 13 | [Console С#OOP13](Console%20%D0%A1%23OOP13/) | 🔗 Делегаты вглубь | Как CLR разворачивает `delegate int MyPointerTypeToSomeMethod(...)` в класс, ссылка на mattwarren.org «How do .NET delegates work», multicast, лямбда-фильтр `Filter(Person[], FilterCondition)` |
+| 14 | [Console C#OOP14](Console%20C%23OOP14/) | 📡 События: Instagram v0.01 | `Publisher` + интерфейс `ISubscriber`: `MakeStory` / `MakeReel` / `PostPhoto`, подписчики случайно лайкают или комментируют — Observer своими руками («[Program.cs](Console%20C%23OOP14/Program.cs)») |
+| 15 | [Console С#OOP15](Console%20%D0%A1%23OOP15/) | 🧮 Коллекции + лямбды | `FilterStudents(s => ...)`: одинаковые оценки ДЗ через `OrderBy` + `SequenceEqual`, парное количество оценок, сумма > 50 — LINQ-стиль мышление поверх списков |
+| 16 | [Console С#OOP16](Console%20%D0%A1%23OOP16/) | 🔁 Студент-система v3 | Итерация 15-го: `List<int>` оценок, `Credits { get; private set; }` — свойства с приватным сеттером; try/catch вокруг всего Main |
+| 17 | [Console C#OOP17](Console%20C%23OOP17/) | 🧠 Generics и память | `SortedSet<int>` в managed heap; пошаговый разбор, что делает `new`: размер объекта, хедер 16 Б, выравнивание до кратности 8 Б, расширение кучи вдвое |
+| 18 | [Console С#OOP18](Console%20%D0%A1%23OOP18/) | ⌨️ Консоль и файлы | `Console.ReadKey(true)` / `KeyAvailable` с `Thread.Sleep(15)` — игровой цикл ввода; `StreamWriter` и запись файлов |
+| 19 | [Console C#OOP19](Console%20C%23OOP19/) | 🔍 LINQ | Query Syntax `from / where / select` по студентам, проекция в анонимный тип, `IEnumerable<string>` — и заметки про XML.Linq на вырост |
 
 ---
 
-🖥️ Системні вимоги та сумісність
+## 🚀 Проекты и практика
 
-**.NET SDK:** 9.0 або новіша
-**Операційні системи:** Windows / Linux / macOS
-**Середовище розробки:** Visual Studio
+| Проект | Тема | Что несёт |
+|---|---|---|
+| [Console С# Project](Console%20%D0%A1%23%20Project/) | 🛒 ФИНАЛЬНЫЙ ПРОЕКТ: интернет-магазин | `OnlineStoreApp` с меню: `ProductRepository`, `ShoppingCart`, `DiscountManager` (процентные и фиксированные скидки), наследники `Electronics` / `Clothing` / `Book`, события `ItemAdded` / `ItemRemoved`. Три документа: [README.md](Console%20%D0%A1%23%20Project/README.md) + [README1.md](Console%20%D0%A1%23%20Project/README1.md) (версия «ElectroShop» с JSON-сохранением) + [INSTRUCTIONS.md](Console%20%D0%A1%23%20Project/INSTRUCTIONS.md) |
+| [online_store_project](online_store_project/) | 🧪 Прогон моделей магазина | Модели из [types.txt](online_store_project/types.txt): событие `PriceChanged` на товаре, индексатор и `operator +=` у корзины ([Cart.cs](online_store_project/Models/Cart.cs)), LINQ `Where` + `OrderBy`, `Checkout` |
+| [ConsoleApp1](ConsoleApp1/) | 🎓 Класс Student (вариант ДЗ) | 217 строк: конструкторы, свойства, `SetCredits` / `SetCourseWorks` / `SetExams`, средний балл и вывод — рабочая лошадка первых ДЗ |
+| [WinFormsApp1](WinFormsApp1/) | 🪟 Первые WinForms | Две кнопки: одна показывает `MessageBox` «P45 hello», вторая — эхо текста из `textBox1` |
+| [WinFormsApp2](WinFormsApp2/) | 🔐 Форма логина | Проверка `Alex` / `1234` → «Welcome!», иначе молчаливый `MessageBox` с пробелом — первая GUI-авторизация |
+| [Console.NET](Console.NET/) | 🗃️ Первый EF Core | `AppDbContext : DbContext`, `EnsureCreated()` (с закомментированным `EnsureDeleted`), `SELECT` пользователей; репозиторий — [UserRepository.cs](Console.NET/Infrastructure/Repositories/UserRepository.cs) |
 
 ---
 
-⚙️ Установка та налаштування
-
-1. Клонуйте репозиторій:
-
-   ```bash
-   git clone https://github.com/ZemNyux/CSharp.git
-   ```
-2. Перейдіть у директорію:
+## 🌱 В корне репозитория
 
-   ```bash
-   cd CSharp/online_store_project
-   ```
-3. Відкрийте проєкт у середовищі розробки (Visual Studio).
-4. Запустіть команду:
+Сквозной мини-проект **«Регистрация и логин»**: [Program.cs](Program.cs) читает логин/пароль, валидирует (минимум 6 символов и цифра), ищет пользователя в БД `AuthDb` (LocalDB через [AppDbContext.cs](AppDbContext.cs)) и регистрирует, если нет. Пароль хешируется **SHA256** — а сам `PasswordHelper` по традиции курса живёт в файле с названием [CashPass.cs](CashPass.cs) 😅. Модель — [User.cs](User.cs) (`Id`, `Username`, `Password`, `CreatedAt`), целевой фреймворк — уже **.NET 10.0**.
 
-   ```bash
-   dotnet run
-   ```
+Рядом валяются обрезки сборки ([ConsoleApp2.slnx](ConsoleApp2.slnx)) и конспект-картинка [ьалюнок.png](%D1%8C%D0%B0%D0%BB%D1%8E%D0%BD%D0%BE%D0%BA.png) (да, в имени опечатка — «малюнок» 🙂).
 
 ---
 
-▶️ Використання
+## 🧩 Мелочи и артефакты
 
-Після запуску програми доступні наступні функції:
-
-* перегляд списку товарів
-* додавання товарів у кошик
-* видалення товарів
-* оформлення замовлення
-* моделювання оплати
+| Что | Тема | Что несёт |
+|---|---|---|
+| [Console C# Project](Console%20C%23%20Project/) | 🤯 А это вообще C++ | `.cpp` + `.vcxproj`: внутри — текстовые заметки «а вот так выглядит csproj WinForms с сериализацией». Кириллическая/латинская путаница имён в чистом виде |
+| [Новая папка (2)](%D0%9D%D0%BE%D0%B2%D0%B0%D1%8F%20%D0%BF%D0%B0%D0%BF%D0%BA%D0%B0%20%282%29/) | 📁 Клон списка типов | Внутри та же копия `список типів для фінального проєкта.txt`, что и в корне — оба файла пустые (0 байт), зато план есть 🙂 |
 
 ---
 
-## ❓ FAQ
-
-📌 Чи можна розширити проєкт?
-Так! Архітектура дозволяє легко додавати нові модулі та класи.
-
-📌 Чи зберігаються дані між запусками?
-Ні, всі дані живуть у пам'яті — це навчальна версія.
+## 🗺️ Куда всё выросло
 
-📌 Чи є графічний інтерфейс?
-Наразі — консольний. Але легко можна перенести на WinForms, WPF або Web API.
+| Из этого репозитория | Выросло → |
+|---|---|
+| Уроки ООП (классы, наследование, интерфейсы) | [DB](https://github.com/ZemNyux/DB) — Win32, потоки, сокеты, EF Core Database First |
+| `Console.NET` — первый EF Core | ASP.NET Core: DI-инъекции, Razor Pages, Swagger |
+| Финальный магазин «OnlineStore» | [ReactProject](https://github.com/ZemNyux/ReactProject) — City Morgue shop на React 18 |
+| События и делегаты (`Instagram v0.01`) | SignalR-чаты: реалтайм без ручного Observer |
+| SHA256-логин из корня | [StoringPassword](https://github.com/ZemNyux/StoringPassword) — уже по-взрослому |
 
 ---
 
-## 📜 Ліцензія
+## 📝 Заметки из практики
 
-Цей проєкт поширюється під ліцензією **MIT**.
-Ви можете вільно використовувати та змінювати код.
+- **Конспекты живут в комментариях.** Половина файлов курса — это код, закомментированный построчно, с заметками между блоков. Урок 7 — 1141 строка, и почти всё это конспект про enum. Так и задумано: Visual Studio хранит историю лучше любого блокнота.
+- **Кириллица против латиницы в именах папок.** `Console C#OOP7` (латинская C) и `Console С#OOP6` (кириллическая С) выглядят одинаково, но это разные буквы — классика, когда папки создавались в разное время на разных раскладках. Все ссылки в таблицах ведут на реальные папки, так что ничего не сломается.
+- **`CashPass.cs` — это не про кассу.** Внутри статический класс `PasswordHelper` с SHA256-хешированием. Имя файла осталось от предыдущей итерации.
+- **Корневой README раньше принадлежал магазину.** Сейчас его текст дублирует `README.md` внутри [Console С# Project](Console%20%D0%A1%23%20Project/) — проект вырос из корня в отдельную папку.
+- **`Console С#OOP4.csproj` / `.sln` вынесены в корень** случайно — при переносе проекта. Живут своей жизнью рядом с настоящей папкой урока 4.
+- **Светофор на enum** (`State : short` с `Stop = 12, Wait = 14, Go = 10`) — любимый пример: встречается и в конспекте урока 7, и в розыгрышах с `Console.ForegroundColor`.
 
 ---
 
-## 🔗 Посилання та ресурси
+## 🔗 Другие репозитории курса
 
-* [Документація .NET](https://learn.microsoft.com/dotnet/)
-* [C# Language Reference](https://learn.microsoft.com/dotnet/csharp/)
-* [Основи GitHub](https://docs.github.com/)
-
----
+| Репозиторий | Что внутри |
+|---|---|
+| [DB](https://github.com/ZemNyux/DB) | Win32 API, многопоточность, сокеты, WebSocket-чат на Fly.io, EF Core Database First |
+| [VSC](https://github.com/ZemNyux/VSC) | Веб-курс: 14 уроков HTML/CSS/JS + эксперименты |
+| [HTML](https://github.com/ZemNyux/HTML) | Экзаменационный сайт-каталог фильмов |
+| [JS35](https://github.com/ZemNyux/JS35) | Firebase Firestore: студенты в реальном времени |
+| [ReactProject](https://github.com/ZemNyux/ReactProject) | City Morgue shop: React 18 + Redux Toolkit + Dexie |
+| [QWEN](https://github.com/ZemNyux/QWEN) | City Morgue SPA: роутинг, Framer Motion, Jest |
-- 
2.47.3

