# Social Network

<p align="center">
  <b>Educational Django social network project with posts, profiles, friends and real-time chats.</b>
</p>

> **Security note:** before publishing this repository on GitHub, move all secret keys, email passwords, SSH passwords and database credentials from `settings.py` to environment variables or a `.env` file. Do not commit real credentials.

![Project architecture](docs/project-overview.svg)

---

## 🇺🇦 Українська версія

## Зміст файлу

1. [Мета створення проєкту](#мета-створення-проєкту)
2. [Склад команди](#склад-команди)
3. [Перелік модулів та технологій](#перелік-модулів-та-технологій)
4. [Як запустити проєкт в роботу](#як-запустити-проєкт-в-роботу)
5. [Зміст проєкту](#зміст-проєкту)
6. [Зображення проєкту](#зображення-проєкту)
7. [Висновок по роботі](#висновок-по-роботі)
8. [English version](#-english-version)

---

## Мета створення проєкту

Мета проєкту **Social Network** — створити навчальну соціальну мережу, у якій користувачі можуть реєструватися, налаштовувати профіль, створювати публікації, додавати друзів і спілкуватися в чатах.

Проєкт корисний для початківця, тому що на одному прикладі показує кілька важливих тем веброзробки:

- створення Django-проєкту з кількома додатками;
- роботу з користувачами, авторизацією та реєстрацією;
- підтвердження реєстрації через email-код;
- створення публікацій, тегів, посилань і зображень;
- роботу з друзями та заявками в друзі;
- використання AJAX/Fetch для динамічного оновлення сторінок;
- використання WebSocket через Django Channels для чатів у реальному часі;
- роботу зі статичними файлами, медіафайлами, шаблонами та базою даних.


---

## Перелік модулів та технологій

### Основні технології

- **Python** — основна мова програмування.
- **Django** — backend-фреймворк для створення вебдодатку.
- **Django Channels** — робота з WebSocket та повідомленнями в реальному часі.
- **Daphne** — ASGI-сервер для Django Channels.
- **SQLite** — локальна база даних для розробки.
- **PostgreSQL** — може використовуватися як база даних для розгортання.
- **HTML, CSS, JavaScript** — frontend-частина проєкту.
- **Fetch API / AJAX** — динамічні запити без повного перезавантаження сторінки.
- **Pillow** — обробка та стиснення зображень.
- **Django Templates** — шаблони сторінок.
- **Django ORM** — робота з моделями та базою даних.

### Основні Django-додатки

| Додаток | Призначення |
|---|---|
| `user_app` | Реєстрація, вхід, вихід, підтвердження email, налаштування користувача |
| `profile_app` | Профіль користувача та псевдонім |
| `post_app` | Створення публікацій, тегів, посилань і зображень |
| `main_app` | Головна сторінка, стрічка публікацій, встановлення username/pseudonym |
| `friends_app` | Друзі, рекомендації, заявки, прийняття та видалення друзів |
| `chat_app` | Особисті та групові чати, повідомлення, зображення, непрочитані повідомлення |
| `social_network` | Головні налаштування, маршрути, ASGI/WSGI, базовий функціонал проєкту |

---

## Як запустити проєкт в роботу

### 1. Клонувати репозиторій

```bash
git clone https://github.com/username/SocialNetwork.git
cd SocialNetwork/social_network
```

### 2. Створити та активувати віртуальне середовище

```bash
python -m venv venv
```

Для Windows:

```bash
venv\Scripts\activate
```

Для macOS/Linux:

```bash
source venv/bin/activate
```

### 3. Встановити залежності

Якщо у проєкті є `requirements.txt`, використайте:

```bash
pip install -r requirements.txt
```

Якщо файлу `requirements.txt` немає, можна встановити основні залежності вручну:

```bash
pip install django channels daphne pillow sshtunnel
```

Для PostgreSQL додатково може знадобитися:

```bash
pip install psycopg2-binary
```

### 4. Перевірити локальні налаштування

Для локального запуску зручно використовувати SQLite. Також перед публікацією потрібно винести секретні дані з `settings.py` у `.env`.

Якщо використовуються WebSocket, перевірте файл:

```text
social_network/social_network/asgi.py
```

У ньому має бути правильний шлях до налаштувань:

```python
os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'social_network.settings')
```

### 5. Виконати міграції

```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Створити адміністратора

```bash
python manage.py createsuperuser
```

### 7. Запустити сервер

```bash
python manage.py runserver
```

Після запуску сайт буде доступний за адресою:

```text
http://127.0.0.1:8000/
```

Сторінка авторизації:

```text
http://127.0.0.1:8000/user/auth/
```

---

## Зміст проєкту

### `user_app`

Додаток відповідає за користувачів. У ньому реалізовано:

- кастомну модель користувача з авторизацією через email;
- форму реєстрації;
- форму входу;
- підтвердження email через шестизначний код;
- вихід з акаунта;
- сторінку налаштувань.

Цей модуль є основою проєкту, тому що всі інші частини пов’язані з користувачем.

### `profile_app`

Додаток відповідає за профіль користувача. У ньому зберігається псевдонім, який може відображатися в публікаціях, чатах і на сторінках друзів.

### `post_app`

Додаток відповідає за публікації. У ньому реалізовано:

- створення постів;
- додавання назви, теми та тексту публікації;
- додавання тегів;
- додавання посилань;
- завантаження зображень;
- стиснення зображень через Pillow;
- пагінацію публікацій;
- AJAX-завантаження списку постів.

Цей модуль показує роботу з формами, моделями, файлами та динамічним оновленням сторінки.

### `main_app`

Додаток відповідає за головну сторінку соціальної мережі. На ній відображається загальна стрічка публікацій. Також тут є логіка встановлення імені користувача та псевдоніма після реєстрації.

### `friends_app`

Додаток відповідає за систему друзів. У ньому реалізовано:

- рекомендації користувачів;
- відправлення заявки в друзі;
- прийняття заявки;
- ігнорування заявки;
- видалення друга;
- сторінку друга з його публікаціями.

Цей модуль показує роботу зі зв’язками між користувачами та обробкою різних статусів дружби.

### `chat_app`

Додаток відповідає за чати. У ньому реалізовано:

- створення особистого чату з другом;
- створення групового чату;
- редагування групи;
- завантаження історії повідомлень;
- надсилання текстових повідомлень;
- надсилання зображень;
- підрахунок непрочитаних повідомлень;
- оновлення повідомлень у реальному часі через WebSocket.

Цей модуль є найскладнішою частиною проєкту, тому що він поєднує Django, JavaScript, WebSocket, базу даних і роботу з медіафайлами.

### `social_network`

Це основна конфігураційна частина проєкту. Тут знаходяться:

- головні URL-маршрути;
- `settings.py`;
- `asgi.py`;
- `wsgi.py`;
- базові шаблони;
- загальні статичні файли;
- налаштування бази даних, медіафайлів, email та Channels.


---

## Висновок по роботі

Під час створення проєкту команда навчилася будувати повноцінний Django-додаток із кількома модулями. Проєкт допоміг краще зрозуміти роботу моделей, форм, шаблонів, URL-маршрутів, авторизації, бази даних, медіафайлів та JavaScript-запитів.

Особливо корисною частиною була реалізація чатів у реальному часі, тому що вона показала різницю між звичайними HTTP-запитами та WebSocket-з’єднанням.

У майбутньому проєкт можна розвивати так:

- додати лайки та коментарі до публікацій;
- додати редагування і видалення постів;
- покращити дизайн профілю користувача;
- додати аватари користувачів;
- додати пошук користувачів і постів;
- додати систему повідомлень;
- підключити Redis для production-версії WebSocket;
- винести секретні дані в `.env`;
- написати автоматичні тести.

---

# 🇬🇧 English version

## Table of Contents

1. [Project Purpose](#project-purpose)
2. [Team Members](#team-members)
3. [Modules and Technologies](#modules-and-technologies)
4. [How to Run the Project](#how-to-run-the-project)
5. [Project Structure and App Description](#project-structure-and-app-description)
6. [Project Images](#project-images)
7. [Conclusion](#conclusion)

---

## Project Purpose

The purpose of **Social Network** is to create an educational social networking web application where users can register, set up their profiles, create posts, add friends and communicate in real-time chats.

This project is useful for beginners because it demonstrates several important web development topics in one application:

- building a Django project with multiple apps;
- working with users, registration and authentication;
- email confirmation using a six-digit code;
- creating posts, tags, links and images;
- building a friend request system;
- using AJAX/Fetch for dynamic page updates;
- using WebSocket with Django Channels for real-time chat;
- working with static files, media files, templates and a database.

---

## Team Members

| Role | Member | GitHub |
|---|---|---|
| Team Leader | Name Surname | [GitHub](https://github.com/username) |
| Developer | Name Surname | [GitHub](https://github.com/username) |
| Developer | Name Surname | [GitHub](https://github.com/username) |

> Replace the names and links with the real team members.

---

## Modules and Technologies

### Main technologies

- **Python** — main programming language.
- **Django** — backend web framework.
- **Django Channels** — WebSocket and real-time communication.
- **Daphne** — ASGI server for Django Channels.
- **SQLite** — local development database.
- **PostgreSQL** — optional production database.
- **HTML, CSS, JavaScript** — frontend part of the project.
- **Fetch API / AJAX** — dynamic requests without full page reload.
- **Pillow** — image processing and compression.
- **Django Templates** — page rendering.
- **Django ORM** — working with database models.

### Django apps

| App | Purpose |
|---|---|
| `user_app` | Registration, login, logout, email confirmation and user settings |
| `profile_app` | User profile and pseudonym |
| `post_app` | Posts, tags, links and images |
| `main_app` | Main feed and username/pseudonym setup |
| `friends_app` | Friends, recommendations, friend requests and friend pages |
| `chat_app` | Private chats, group chats, messages, images and unread messages |
| `social_network` | Main settings, routes, ASGI/WSGI and shared project configuration |

---

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/username/SocialNetwork.git
cd SocialNetwork/social_network
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
```

For Windows:

```bash
venv\Scripts\activate
```

For macOS/Linux:

```bash
source venv/bin/activate
```

### 3. Install dependencies

If the project has `requirements.txt`, use:

```bash
pip install -r requirements.txt
```

If there is no `requirements.txt`, install the main dependencies manually:

```bash
pip install django channels daphne pillow sshtunnel
```

For PostgreSQL, you may also need:

```bash
pip install psycopg2-binary
```

### 4. Check local settings

For local development, SQLite is the easiest database option. Before publishing the project, move all secret values from `settings.py` to a `.env` file.

If WebSocket is used, check this file:

```text
social_network/social_network/asgi.py
```

The settings module should be configured like this:

```python
os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'social_network.settings')
```

### 5. Run migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Create an admin user

```bash
python manage.py createsuperuser
```

### 7. Start the server

```bash
python manage.py runserver
```

After starting the server, the project will be available at:

```text
http://127.0.0.1:8000/
```

Authentication page:

```text
http://127.0.0.1:8000/user/auth/
```

---

## Project Structure and App Description

### `user_app`

This app is responsible for user management. It includes:

- a custom user model with email-based authentication;
- registration form;
- login form;
- email confirmation with a six-digit code;
- logout functionality;
- user settings page.

This module is the foundation of the project because all other features are connected to users.

### `profile_app`

This app stores the user profile data. It contains a pseudonym that can be displayed in posts, chats and friend pages.

### `post_app`

This app is responsible for publications. It includes:

- creating posts;
- adding a title, topic and content;
- adding tags;
- adding links;
- uploading images;
- compressing images with Pillow;
- post pagination;
- AJAX loading of post lists.

This module demonstrates work with forms, models, files and dynamic page updates.

### `main_app`

This app is responsible for the main social network page. It displays the general feed of posts. It also contains logic for setting the username and pseudonym after registration.

### `friends_app`

This app is responsible for the friend system. It includes:

- user recommendations;
- sending friend requests;
- accepting requests;
- ignoring requests;
- deleting friends;
- displaying a friend page with the user’s posts.

This module demonstrates relations between users and different friendship statuses.

### `chat_app`

This app is responsible for messaging. It includes:

- creating private chats with friends;
- creating group chats;
- editing groups;
- loading message history;
- sending text messages;
- sending images;
- counting unread messages;
- real-time updates through WebSocket.

This is one of the most complex parts of the project because it combines Django, JavaScript, WebSocket, database models and media files.

### `social_network`

This is the main configuration part of the project. It contains:

- main URL routes;
- `settings.py`;
- `asgi.py`;
- `wsgi.py`;
- base templates;
- shared static files;
- database, media, email and Channels configuration.

---

## Project Images

### General architecture

![Project architecture](docs/project-overview.svg)

### Project logo

![Project logo](social_network/static/images/logo_image.png)

### Authentication page illustration

![Authentication illustration](social_network/static/images/auth_image.png)

> You can also add real screenshots of the `main`, `post`, `friends` and `chat` pages to the `docs/screenshots/` folder.

---

## Conclusion

During the development of this project, the team learned how to build a complete Django application with several modules. The project helped us understand models, forms, templates, URL routing, authentication, databases, media files and JavaScript requests.

The most useful part was the implementation of real-time chat, because it showed the difference between regular HTTP requests and WebSocket connections.

In the future, the project can be improved by adding:

- likes and comments for posts;
- editing and deleting posts;
- improved user profile design;
- user avatars;
- search for users and posts;
- notification system;
- Redis for production WebSocket support;
- `.env` configuration for secret values;
- automated tests.
