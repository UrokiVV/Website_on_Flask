# Website\_on\_Flask

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python\&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-2.x-black?logo=flask)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-1.4-red?logo=sqlite\&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Active-success)

---

## 📌 Описание проекта

Проект демонстрирует создание простого веб-сайта с использованием **Flask** и **Flask-SQLAlchemy**.
Он реализует базовую функциональность регистрации и авторизации пользователей, а также работу с профилями.

### Основные возможности:

* 📂 Создание базы данных пользователей
* 📝 Регистрация новых пользователей
* 🔑 Авторизация и вход в "закрытую часть" сайта
* 👤 Просмотр и редактирование профиля пользователя

---

## ⚙️ Архитектура проекта

В основе лежит стандартная структура приложения **Flask**:

* `main.py` — основной модуль запуска сайта
* `create_db.py` — модуль для инициализации базы данных
* Пакет `app/`, в котором расположены ключевые компоненты:

  * `models.py` — описание модели базы данных (**User**)
  * `routes.py` — маршруты и логика работы страниц
  * `forms.py` — формы ввода и валидация данных
  * `templates/` — HTML-шаблоны с использованием наследования

---

## 🛠 Требования

Перед запуском убедитесь, что установлены:

* Python **3.x**
* Flask
* Flask-SQLAlchemy
* Flask-WTF
* email\_validator

Установка зависимостей:

```bash
pip install flask flask-sqlalchemy flask-wtf email_validator
```

---

## 🚀 Запуск проекта

1. Клонируйте репозиторий или скачайте проект.
2. Перейдите в директорию проекта:

   ```bash
   cd Website_on_Flask
   ```
3. Создайте базу данных:

   ```bash
   python create_db.py
   ```
4. Запустите сервер:

   ```bash
   python main.py
   ```
5. Откройте сайт в браузере по адресу:

   ```
   http://127.0.0.1:5000
   ```

---

## 🖼 Скриншоты интерфейса

### 🔹 Главная страница

![Главная страница](docs/screenshots/home.png)

### 🔹 Регистрация пользователя

![Регистрация](docs/screenshots/register.png)

### 🔹 Авторизация

![Авторизация](docs/screenshots/login.png)

### 🔹 Главная страница авторизированного пользователя

![Главная страница](docs/screenshots/home_user.png)

### 🔹 Профиль пользователя

![Профиль](docs/screenshots/profile.png)

### 🔹 Редактирование профиля пользователя

![Профиль](docs/screenshots/edit_profile.png)

### 🔹 Редактирование профиля прошло успешно

![Профиль](docs/screenshots/edit_ok.png)


### 🔹 Ноаый профиль пользователя после редактирования

![Профиль](docs/screenshots/profile_new.png)

---

## 📚 Дополнительная информация

* Шаблоны (`templates/`) используют механизм наследования (`base.html` → дочерние страницы).
* Валидация форм реализована через **WTForms**.
* Структура легко расширяется — можно добавлять новые модели, страницы и бизнес-логику.

