# Coffee Shop REST API

Бэкенд для интернет-магазина кофе, разработанный на Django и Django REST Framework.

## 🛠 Стек технологий:
* Python, Django
* Django REST Framework (DRF)
* SimpleJWT (JWT-аутентификация)
* drf-spectacular (Swagger UI)
* SQLite (база данных)

## 📋 Реализованный функционал:
* База данных из 4 связанных таблиц (`Category`, `Product`, `Order`, `OrderItem`).
* Полный CRUD (создание, чтение, обновление, удаление).
* Обязательная JWT-аутентификация (доступ только по токену).
* Пагинация для всех списковых представлений.
* Интерактивная документация Swagger с кнопкой Authorize.

## 🚀 Как запустить локально:
1. Клонируйте репозиторий: `git clone https://github.com/chuenkovaksenia08-ctrl/coffee-shop-api.git`
2. Создайте виртуальное окружение и активируйте его.
3. Установите зависимости: `pip install -r requirements.txt`
4. Примените миграции: `python manage.py migrate`
5. Запустите сервер: `python manage.py runserver`
6. Перейдите в Swagger: `http://127.0.0.1:8000/api/docs/`
