# Java QA Automation

![Java](https://img.shields.io/badge/Java-11%2B-ED8B00?logo=openjdk&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-Build-02303A?logo=gradle&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?logo=apachemaven&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-WebDriver-43B02A?logo=selenium&logoColor=white)
![Selenide](https://img.shields.io/badge/Selenide-UI%20Tests-2E7D32)

Коллекция учебных проектов по автоматизации тестирования на **Java**: модульные тесты, REST API тестирование, UI-тесты на Selenium и Selenide, генерация тестовых данных, паттерны проектирования и Page Object Model.

## Содержание

| № | Папка | Тема | Стек |
|---|---|---|---|
| 01 | [`01-gradle-cashback-service`](./01-gradle-cashback-service/) | Настройка сборки Gradle и CI для сервиса кешбэка | Java, Gradle, JUnit, GitHub Actions |
| 02 | [`02-bank-accounts-team-project`](./02-bank-accounts-team-project/) | Командный проект: тестирование банковских счетов (`CreditAccount`, `SavingAccount`) | Java, Maven, JUnit 5 |
| 03 | [`03-rest-api-echo`](./03-rest-api-echo/) | Базовое тестирование REST API (Postman Echo) | Java, Gradle, REST Assured |
| 04 | [`04-rest-api-mobile-bank`](./04-rest-api-mobile-bank/) | Тестирование REST API мобильного банка (V1–V6, валидация схем) | Java, Gradle, REST Assured, JSON Schema |
| 05 | [`05-selenium-card-order`](./05-selenium-card-order/) | UI-тестирование формы заказа карты и валидации полей | Java, Selenium WebDriver, JUnit 5 |
| 06 | [`06-selenide-card-delivery`](./06-selenide-card-delivery/) | UI-тестирование формы доставки карты | Java, Selenide, JUnit 5 |
| 07 | [`07-patterns-data-generation`](./07-patterns-data-generation/) | Паттерны проектирования: генерация данных (JavaFaker, Lombok) и перепланирование доставки | Java, Selenide, JavaFaker, Lombok |
| 08 | [`08-patterns-test-mode-auth`](./08-patterns-test-mode-auth/) | Паттерны проектирования: test-mode, подготовка данных через API и тестирование авторизации | Java, Selenide, REST Assured, Lombok |
| 09 | [`09-page-object-money-transfer`](./09-page-object-money-transfer/) | Page Object Model: авторизация, 2FA-верификация и перевод средств между картами | Java, Selenide, Page Object |

## Быстрый старт

Каждый подпроект автономен и запускается из своей директории:

- **Gradle-проекты** (`01`, `03`–`09`):
  ```bash
  cd <папка-проекта>
  # При наличии тестируемого приложения в artifacts/ запустите его в отдельном терминале:
  # java -jar artifacts/<app>.jar
  ./gradlew test
  ```
- **Maven-проект** (`02-bank-accounts-team-project`):
  ```bash
  cd 02-bank-accounts-team-project
  mvn test
  ```
