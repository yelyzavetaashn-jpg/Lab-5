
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

        API -->|"provides"| IAPI
        IAPI -->|"requires"| UI

        LS -->|"provides"| ILS
        ILS -->|"requires"| API

        US -->|"provides"| IUS
        IUS -->|"requires"| API

        UR -->|"provides"| IUR
        IGR -->|"requires"| LS
        GR -->|"provides"| IGR

        GER -->|"provides"| IGER
        IGER -->|"requires"| LS

        LR -->|"provides"| ILR
        ILR -->|"requires"| LS

        LGR -->|"provides"| ILGR
        ILGR -->|"requires"| LS

        UR -->|"provides"| IUR
        IUR -->|"requires"| US

        DB -->|"provides"| IDA
        IDA -->|"requires"| UR
        IDA -->|"requires"| GR
        IDA -->|"requires"| GER
        IDA -->|"requires"| LR
        IDA -->|"requires"| LGR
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

**Provided interfaces (надані):**
- IGameLibraryAPI — API Controller.
- ILibraryService — LibraryService.
- IUserService — UserService.
- IUserRepository — UserRepository.
- IGameRepository — GameRepository.
- IGenreRepository — GenreRepository.
- ILibraryRepository — LibraryRepository.
- ILibraryGameRepository — LibraryGameRepository.
- IDataAccess — Database.

**Required interfaces (необхідні):**
- UI потребує IGameLibraryAPI.
- API Controller потребує ILibraryService та IUserService.
- LibraryService потребує інтерфейси репозиторіїв.
- UserService потребує IUserRepository.
- Репозиторії потребують IDataAccess для роботи з базою даних.
