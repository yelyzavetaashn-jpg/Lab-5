
# UML Component Diagram — Video Game Library

```mermaid
flowchart TB
    User(["Користувач"])

    subgraph SYSTEM["Межа системи — Video Game Library"]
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
            LR["«component» LibraryRepository"]
            LGR["«component» LibraryGameRepository"]
        end

        DB[("«database» Video Game Library DB")]

        UI -->|"required: IGameLibraryAPI"| API

        API -->|"required: ILibraryService"| LS
        API -->|"required: IUserService"| US

        LS -->|"required: IUserRepository"| UR
        LS -->|"required: IGameRepository"| GR
        LS -->|"required: ILibraryRepository"| LR
        LS -->|"required: ILibraryGameRepository"| LGR

        US -->|"required: IUserRepository"| UR

        UR -->|"required: IDataAccess"| DB
        GR -->|"required: IDataAccess"| DB
        LR -->|"required: IDataAccess"| DB
        LGR -->|"required: IDataAccess"| DB
    end

    User -->|"взаємодія"| UI

    classDef component fill:#e8f1ff,stroke:#3973ac,color:#172b4d,stroke-width:1.5px;
    classDef database fill:#fff0d9,stroke:#b7791f,color:#663c00,stroke-width:1.5px;
    class UI,API,LS,US,UR,GR,LR,LGR component;
    class DB database;
```

## Пояснення інтерфейсів

- **IGameLibraryAPI** — інтерфейс взаємодії UI з API Controller.
- **ILibraryService** — інтерфейс операцій з особистою бібліотекою.
- **IUserService** — інтерфейс роботи з користувачами.
- **IUserRepository** — інтерфейс доступу до даних користувачів.
- **IGameRepository** — інтерфейс доступу до каталогу ігор.
- **ILibraryRepository** — інтерфейс доступу до бібліотек.
- **ILibraryGameRepository** — інтерфейс роботи зі зв'язками бібліотек та ігор.
- **IDataAccess** — інтерфейс взаємодії репозиторіїв із базою даних.
