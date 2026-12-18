# Lab 5 — UML Component Diagram

## Тема

Архітектурне моделювання системи Video Game Library за допомогою UML Component Diagram.

## Мета

Побудувати компонентну модель архітектури системи з визначенням основних компонентів, наданих і необхідних інтерфейсів, залежностей між компонентами та меж системи.

## Архітектура

Система використовує багаторівневу архітектуру з чотирма рівнями:

- **Presentation** — користувацький інтерфейс (UI).
- **Backend** — бізнес-логіка (LibraryService, CatalogService).
- **Data Access** — репозиторії для роботи з даними.
- **Database** — база даних Video Game Library.

Взаємодія UI з Backend відбувається через HTTP та інтерфейс IGameLibraryAPI. Для доступу до бази даних використовується SQL.

## Структура репозиторію

- `spec.md` — специфікація архітектури, опис компонентів, протоколів і таблиця трасування.
- `component-diagram.puml` — UML Component Diagram у форматі PlantUML.
- `DEFENSE.md` — обґрунтування архітектурних рішень, аудит розбіжностей і перевірка узгодженості.

## Попередні лабораторні роботи

Архітектурна модель розроблена на основі попередніх етапів моделювання системи:

- [Lab1 — ER-модель бази даних](https://github.com/yelyzavetaashn-jpg/Lab1)
- [Lab2 — Use Case Model](https://github.com/yelyzavetaashn-jpg/Lab-2)
- [Lab3 — Sequence Diagrams](https://github.com/yelyzavetaashn-jpg/Lab-3)
- [Lab4 — Activity Diagram](https://github.com/yelyzavetaashn-jpg/Lab-4)

## Предметна область

Video Game Library — система для перегляду каталогу відеоігор, пошуку ігор, перегляду інформації про них, фільтрації за жанрами та керування особистою бібліотекою користувача.
