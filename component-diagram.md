# UML Component Diagram — Video Game Library

```mermaid
flowchart TB
    User(["Користувач"])

    subgraph SYSTEM["МЕЖА СИСТЕМИ — VIDEO GAME LIBRARY"]
        direction TB

        subgraph PRESENTATION["Рівень інтерфейсу"]
            UI["«component» UI"]
        end

        subgraph BACKEND["Рівень Backend"]
            API["«component» API Controller"]
            LS["«component» LibraryService"]
            US["«component» UserService"]
        end

        subgraph DATA["Рівень Data Access"]
            UR["«component» UserRepository"]
            GR["«component» GameRepository"]
            GER["«component» GenreRepository"]
            LR["«component» LibraryRepository"]
            LGR["«component» LibraryGameRepository"]
        end

        DB[("«database» Video Game Library DB")]

        IAPI(["IGameLibraryAPI"])
        ILS(["ILibraryService"])
        IUS(["IUserService"])
        IUR(["IUserRepository"])
        IGR(["IGameRepository"])
        IGER(["IGenreRepository"])
        ILR(["ILibraryRepository"])
        ILGR(["ILibraryGameRepository"])
        IDA(["IDataAccess"])

        %% Надані інтерфейси
        API -->|"provides"| IAPI
        LS -->|"provides"| ILS
        US -->|"provides"| IUS
        UR -->|"provides"| IUR
        GR -->|"provides"| IGR
        GER -->|"provides"| IGER
        LR -->|"provides"| ILR
        LGR -->|"provides"| ILGR
        DB -->|"provides"| IDA

        %% Необхідні інтерфейси
        UI -->|"requires"| IAPI
        API -->|"requires"| ILS
        API -->|"requires"| IUS

        LS -->|"requires"| IUR
        LS -->|"requires"| IGR
        LS -->|"requires"| IGER
        LS -->|"requires"| ILR
        LS -->|"requires"| ILGR

        US -->|"requires"| IUR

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

## Пояснення інтерфейсів

### Provided interfaces (надані)

- `IGameLibraryAPI` — надається компонентом API Controller.
- `ILibraryService` — надається компонентом LibraryService.
- `IUserService` — надається компонентом UserService.
- `IUserRepository` — надається компонентом UserRepository.
- `IGameRepository` — надається компонентом GameRepository.
- `IGenreRepository` — надається компонентом GenreRepository.
- `ILibraryRepository` — надається компонентом LibraryRepository.
- `ILibraryGameRepository` — надається компонентом LibraryGameRepository.
- `IDataAccess` — інтерфейс доступу до бази даних.

### Required interfaces (необхідні)

- UI потребує `IGameLibraryAPI` для надсилання запитів.
- API Controller потребує `ILibraryService` та `IUserService` для обробки запитів.
- LibraryService потребує інтерфейси репозиторіїв для перевірки користувача, гри та роботи з бібліотекою.
- UserService потребує `IUserRepository` для отримання інформації про користувачів.
- Репозиторії потребують `IDataAccess` для взаємодії з базою даних.

## Межа системи

До межі системи Video Game Library входять UI, Backend, Data Access та Database. Користувач є зовнішнім учасником і взаємодіє із системою через UI.

## Зовнішні інтеграції

У поточній моделі зовнішні інтеграції не передбачені, оскільки попередні вимоги не визначають взаємодію з платіжними сервісами, SMS, електронною поштою або сторонніми системами авторизації.
