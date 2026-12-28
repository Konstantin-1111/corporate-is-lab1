# Corporate IS — Lab 1 & Lab 2

Лабораторные работы №1 и №2 по предмету «Разработка корпоративных информационных систем».

## Идея мини-ИС
Учебная CRM-система для учёта сотрудников и отделов компании. Реализован справочник сотрудников (ФИО, должность, дата приёма, отдел) с CRUD-интерфейсом через Django Admin и REST API на Django REST Framework.

## Стек технологий
- Python 3.10
- Django 5.2
- Django REST Framework 3.18
- PostgreSQL 16 (в Docker)
- Docker Compose
- python-dotenv, psycopg2-binary

## Как запустить проект

1. Склонировать репозиторий:
   git clone https://github.com/Konstantin-1111/corporate-is-lab1.git
   cd corporate-is-lab1

2. Создать и активировать виртуальное окружение:
   py -3.10 -m venv venv
   .\venv\Scripts\Activate.ps1

3. Установить зависимости:
   pip install -r requirements.txt

4. Создать файл .env в корне проекта (он не коммитится в Git):
   POSTGRES_DB=corporate_is
   POSTGRES_USER=corporate_is
   POSTGRES_PASSWORD=corporate_is_password
   POSTGRES_HOST=localhost
   POSTGRES_PORT=5432

5. Поднять базу данных PostgreSQL в Docker:
   docker compose up -d

6. Применить миграции и создать суперпользователя:
   python manage.py migrate
   python manage.py createsuperuser

7. Запустить сервер разработки:
   python manage.py runserver

8. Открыть в браузере:
   - Админка: http://127.0.0.1:8000/admin/
   - REST API (список сотрудников): http://127.0.0.1:8000/api/employees/
   - REST API (список отделов): http://127.0.0.1:8000/api/departments/

## Примеры запросов к API

Получить список сотрудников:
curl http://127.0.0.1:8000/api/employees/

Создать сотрудника (POST):
curl -X POST http://127.0.0.1:8000/api/employees/ -H "Content-Type: application/json" -d "{\"full_name\": \"Иванова Анна\", \"position\": \"Менеджер\", \"hired_at\": \"2026-09-15\", \"department\": 1}"

Обновить должность (PATCH):
curl -X PATCH http://127.0.0.1:8000/api/employees/1/ -H "Content-Type: application/json" -d "{\"position\": \"Ведущий менеджер\"}"

Удалить сотрудника (DELETE):
curl -X DELETE http://127.0.0.1:8000/api/employees/2/

Получить список отделов:
curl http://127.0.0.1:8000/api/departments/