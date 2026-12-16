# UML Component Diagram — Video Game Library

```mermaid
flowchart TB
    User(["Користувач"])

    subgraph SYSTEM["МЕЖА СИСТЕМИ — VIDEO GAME LIBRARY"]
        direction TB

        subgraph PRESENTATION["1. Рівень інтерфейсу"]
            direction TB
            UI["UI"]
            IAPI(["IGameLibraryAPI"])
            UI -->|"requires"| IAPI
        end

        subgraph BACKEND["2. Рівень Backend"]
            direction TB
            API["API Controller"]
            LS["LibraryService"]
            US["UserService"]

            ILS(["ILibraryService"])
            IUS(["IUserService"])

            API -->|"provides"| IAPI
            API -->|"requires"| ILS
            API -->|"requires"| IUS
            LS -->|"provides"| ILS
            US -->|"provides"| IUS
        end

        subgraph DATA["3. Рівень Data Access"]
            direction TB

            UR["UserRepository"]
            GR["GameRepository"]
            GER["GenreRepository"]
            LR["LibraryRepository"]
            LGR["LibraryGameRepository"]

            IUR(["IUserRepository"])
            IGR(["IGameRepository"])
            IGER(["IGenreRepository"])
            ILR(["ILibraryRepository"])
            ILGR(["ILibraryGameRepository"])

            UR -->|"provides"| IUR
            GR -->|"provides"| IGR
            GER -->|"provides"| IGER
            LR -->|"provides"| ILR
            LGR -->|"provides"| ILGR
        end

        subgraph DATABASE["4. Рівень бази даних"]
            direction TB
            DB[("Video Game Library DB")]
            IDA(["IDataAccess"])
            DB -->|"provides"| IDA
        end

        %% Залежності сервісів від репозиторіїв
        LS -->|"requires"| IUR
        LS -->|"requires"| IGR
        LS -->|"requires"| IGER
        LS -->|"requires"| ILR
        LS -->|"requires"| ILGR
        US -->|"requires"| IUR

        %% Залежності репозиторіїв від бази даних
        UR -->|"requires"| IDA
        GR -->|"requires"| IDA
        GER -->|"requires"| IDA
        LR -->|"requires"| IDA
        LGR -->|"requires"| IDA
    end

    User -->|"взаємодіє"| UI

    classDef component fill:#e8f1ff,stroke:#3973ac,color:#172b4d;
    classDef interface fill:#e5f5e9,stroke:#39834a,color:#174d28;
    classDef database fill:#fff0d9,stroke:#b7791f,color:#663c00;

    class UI,API,LS,US,UR,GR,GER,LR,LGR component;
    class IAPI,ILS,IUS,IUR,IGR,IGER,ILR,ILGR,IDA interface;
    class DB database;
```

## 2. Надані інтерфейси (Provided Interfaces)

Надані інтерфейси визначають функції, які компоненти системи пропонують іншим компонентам для взаємодії.

- **IGameLibraryAPI** — надається компонентом API Controller та забезпечує взаємодію з користувацьким інтерфейсом.
- **ILibraryService** — надається компонентом LibraryService та забезпечує виконання операцій з особистою бібліотекою.
- **IUserService** — надається компонентом UserService та забезпечує роботу з інформацією про користувачів.
- **IUserRepository** — надається компонентом UserRepository та забезпечує доступ до даних користувачів.
- **IGameRepository** — надається компонентом GameRepository та забезпечує отримання даних про ігри.
- **IGenreRepository** — надається компонентом GenreRepository та забезпечує доступ до даних про жанри.
- **ILibraryRepository** — надається компонентом LibraryRepository та забезпечує роботу з даними особистих бібліотек.
- **ILibraryGameRepository** — надається компонентом LibraryGameRepository та забезпечує керування зв'язками між бібліотеками та іграми.
- **IDataAccess** — надається рівнем бази даних та визначає спосіб взаємодії з нею.

## 3. Необхідні інтерфейси (Required Interfaces)

Необхідні інтерфейси визначають функції інших компонентів, які потрібні для виконання власних завдань.

- **UI** потребує `IGameLibraryAPI` для надсилання запитів до системи.
- **API Controller** потребує `ILibraryService` та `IUserService` для передавання запитів на обробку.
- **LibraryService** потребує `IUserRepository`, `IGameRepository`, `IGenreRepository`, `ILibraryRepository` та `ILibraryGameRepository` для перевірки даних і виконання операцій з бібліотекою.
- **UserService** потребує `IUserRepository` для отримання інформації про користувачів.
- **Репозиторії** потребують `IDataAccess` для взаємодії з базою даних.

## 4. Межа системи

Межа системи визначає компоненти, які входять до складу Video Game Library. Усередині межі розташовані користувацький інтерфейс, Backend, рівень доступу до даних і база даних. Користувач знаходиться за межами системи та взаємодіє з нею через UI.

## 5. Зовнішні інтеграції

У межах поточної архітектурної моделі зовнішні інтеграції не передбачені. Це відповідає попереднім вимогам до системи, у яких не визначено взаємодію з платіжними сервісами, SMS, електронною поштою або сторонніми системами авторизації.
