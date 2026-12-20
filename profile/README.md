# Cooperative Habitat

CoHab — веб-приложение для семейных задач и общения. В нём можно распределять домашние обязанности, обсуждать дела в семейном чате и получать уведомления об изменениях.

[Открыть CoHab](https://cohab.magofrays.ru)

## Возможности

- Создание семьи и вступление по коду приглашения. Участник может выйти из семьи, а владелец может исключить участника или удалить семью.
- Семейные роли с настраиваемыми правами доступа.
- Назначение задач, установка дедлайнов, отметка о выполнении и проверка результата. Актуальные задачи отображаются по возрастанию дедлайна.
- Семейный чат с историей сообщений, ответами, реакциями и отметками о прочтении.
- Уведомления о событиях в семье и изменениях задач.
- Вход по паролю или через Google и редактирование персональных данных.

## Компоненты

| Репозиторий | Назначение | Технологии |
| --- | --- | --- |
| [CoHab-client](https://github.com/CooperativeHabitat/CoHab-client) | Веб-интерфейс для семей, задач, чата и профиля | Vue 3, TypeScript, Vite, Pinia, Vue Router |
| [CoHab-family](https://github.com/CooperativeHabitat/CoHab-family) | REST API для аккаунтов, семей, приглашений, ролей и задач | Java 25, Spring Boot, Spring Security, Spring Data JPA, PostgreSQL, Redis, Liquibase, Swagger UI и OpenAPI |
| [CoHab-chat](https://github.com/CooperativeHabitat/CoHab-chat) | Семейный чат и доставка уведомлений | Kotlin, Spring Boot, RSocket поверх WebSocket, Kafka, MongoDB, TimescaleDB, Redis |

Веб-клиент обращается к CoHab-family по REST, а к CoHab-chat — по RSocket. CoHab-family публикует события уведомлений в Kafka. CoHab-chat сохраняет уведомления в TimescaleDB и доставляет их подключённым клиентам. История чата хранится в MongoDB. Семейные права доступа кэшируются в Redis. После входа по паролю или через Google CoHab выдаёт собственные access- и refresh-токены.

[CoHab-gateway](https://github.com/CooperativeHabitat/CoHab-gateway) и [CoHab-scheduler](https://github.com/CooperativeHabitat/CoHab-scheduler) ведутся отдельно. Текущая конфигурация Docker Compose запускает веб-клиент, CoHab-family и CoHab-chat с их зависимостями. Операции с задачами обслуживает CoHab-family.

## Разработка

- Конфигурация Docker Compose, настройки окружения и запуск REST API описаны в [репозитории CoHab-family](https://github.com/CooperativeHabitat/CoHab-family).
- Миграции базы данных выполняет Liquibase. REST API описан в OpenAPI и доступен для проверки через Swagger UI.
- Интеграционные тесты CoHab-family используют JUnit, Testcontainers и WireMock. GitHub Actions запускает проверки бэкенда. Веб-клиент проверяется командами `npm test` и `npm run build`.

## Обратная связь

Об ошибках и предложениях сообщайте в Issues соответствующего репозитория. Изменения можно предложить через Pull Request.

Поддержка проекта — [magofrays](https://github.com/magofrays) · [электронная почта](mailto:vadimpozdeev2005@gmail.com).
