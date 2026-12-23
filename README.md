# Финансовый трекер (CLI, Java)

Консольный учёт доходов и расходов: пользователи, бюджеты по категориям, уведомления, отчёты, CSV.

## Запуск

```bash
javac FinanceApp.java
java FinanceApp
```

Данные сохраняются в `finance.dat` при выходе (`exit`).

## Команды

| Команда | Описание |
|---|---|
| `register` / `login` / `logout` | Регистрация, вход, выход |
| `add_income` / `add_expense` | Добавить доход / расход (интерактивно) |
| `set_budget` / `edit_budget` / `budgets` | Управление месячными бюджетами по категориям |
| `rename_category` | Переименовать категорию везде |
| `list_tx` | Последние операции |
| `summary` | Сводка за текущий месяц |
| `report` | Отчёт по периоду и категориям |
| `export_csv` / `import_csv` | Экспорт / импорт операций |
| `help` / `exit` | Справка, выход с сохранением |

## Архитектура

Однофайловая: все классы в `FinanceApp.java`.

- **CLI** — `FinanceApp`: цикл команд и ввод/вывод.
- **Модель** — `AppData`, `UserAccount`, `Wallet`, `Transaction`, `CategoryBudget` (Serializable).
- **Сервисы** — `AuthService` (регистрация/вход), `WalletService` (операции, бюджеты, отчёты, CSV).
- **Хранение** — `DataStore`: Java-сериализация в `finance.dat`.

## Тесты

JUnit 5, каталог `src/test/java/org/example`, нейминг вида `AuthServiceTest.java`.

```bash
mvn test
mvn test -Dtest=AuthServiceTest
```
