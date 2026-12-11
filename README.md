# Кирилл Ходаревский

**JavaScript-разработчик · React, Vue, TypeScript**

Более пяти лет занимаюсь коммерческой веб-разработкой. В Dapsite делал клиентские сайты, сейчас работаю DevOps-инженером в «Алабуге» и дорабатываю внутренние инструменты команды. Мне интересно вести функцию целиком — от того, что человек видит на экране, до того, как сервер обрабатывает его действия.

[Попробовать FAQ на React](https://khodarevskii.github.io/takt-faq-demo/) · [Посмотреть, как я тестирую оформление заказа в Cypress](https://github.com/Khodarevskii/stellar-burgers/blob/review/cypress/e2e/constructor.cy.tsx)

## Vikunja · планирование задач

Команде управления проектами нужен был календарь, в котором можно сразу запланировать работу. Я встроил FullCalendar в наш форк Vikunja на Vue 3 и TypeScript. Теперь пользователь выделяет даты и создаёт задачу прямо в календаре. Расписание можно посмотреть на месяц, неделю или день.

Ещё одна задача касалась прогресса. Две подзадачи могут требовать разного объёма работы, а простой счётчик покажет 50 %, как только закрыта одна из них. Я добавил в интерфейс веса подзадач и реализовал расчёт на Go. Так в карточке видно, какая доля работы уже выполнена.

![Пример расчёта. Подзадача весом 60 % выполнена, подзадача весом 40 % открыта. Общая готовность составляет 60 %.](./assets/vikunja-progress.png)

[Код календаря](https://github.com/Khodarevskii/vikunja-calendar/blob/main/frontend/src/views/tasks/CalendarView.vue#L753-L778) · [Веса в интерфейсе](https://github.com/Khodarevskii/vikunja-calendar/blob/main/frontend/src/components/tasks/partials/TaskDecomposition.vue#L68-L80) · [Расчёт на сервере](https://github.com/Khodarevskii/vikunja-calendar/blob/main/pkg/models/task_progress.go#L152-L185)

## Dapsite · коммерческая разработка

- **Свет детям.** Разрабатывал пользовательский интерфейс на React.
- **Сити Мобил.** Самостоятельно реализовал фронтенд сайта на JavaScript и интегрировал его с 1С-Битрикс на PHP.
- **Twigo.** Участвовал в командной разработке интернет-магазина электроники. [Кейс в портфолио Dapsite](https://dapsite.ru/portfolio/internet-magazin-twigo/)

## FILM! · сервис бронирования билетов

В учебном проекте Яндекс Практикума разработал API кинотеатра на TypeScript и NestJS. Через него зритель выбирает фильм, сеанс и места. При оформлении заказа сервер проверяет занятость мест для каждого сеанса. Для хранения фильмов и расписания использовал PostgreSQL и TypeORM.

[Код API](https://github.com/Khodarevskii/film-react-nest/tree/deploy/backend/src) · [Проверка мест при бронировании](https://github.com/Khodarevskii/film-react-nest/blob/deploy/backend/src/repository/films.repository.ts) · [Запуск через Docker Compose](https://github.com/Khodarevskii/film-react-nest/blob/deploy/README.md#запуск-через-docker-compose)
