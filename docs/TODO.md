# TODO List for Django Learning Project

## #0 Setup & Initialization
- [x] Установить Python, pip, virtualenv
- [x] Создать и активировать виртуальное окружение
- [x] Установить Django (`pip install django`)
- [x] Создать новый проект Django (`django-admin startproject mysite`)
- [x] Запустить development server (`python manage.py runserver`)
- [x] Изучить структуру проекта (settings.py, urls.py, wsgi/asgi.py)
- [x] Инициализировать Git, создать `.gitignore`, залить начальный код на GitHub

## #1 First App & Basic Views
- [ ] Создать первое приложение (`python manage.py startapp polls`)
- [ ] Создать простую view (например, приветствие)
- [ ] Сопоставить URL с view (`urls.py`)
- [ ] Настроить маршрутизацию между проектом и приложением
- [ ] Добавить статическую страницу (HTML шаблон)

## #2 Models & Database
- [ ] Определить модель данных (например, Article, User)
- [ ] Выполнить миграции (`makemigrations`, `migrate`)
- [ ] Изучить и использовать Django Admin
- [ ] Добавить/редактировать записи через админку

## #3 Templates & Frontend Basics
- [ ] Подключить HTML-шаблоны
- [ ] Передать данные из view в шаблон
- [ ] Использовать шаблонный язык Django (переменные, циклы, условия)
- [ ] Сделать список записей (например, список статей)

## #4 Forms & User Input
- [ ] Создать Django Form
- [ ] Обработать отправку формы
- [ ] Сохранить данные формы в модель
- [ ] Валидация данных формы

## #5 Advanced Features (Optional for Portfolio)
- [ ] Добавить регистрацию/аутентификацию пользователей
- [ ] Использовать встроенные возможности авторизации (login, logout)
- [ ] Добавить CRUD операции (Create, Read, Update, Delete) для модели
- [ ] Сделать стилизацию с помощью CSS или Bootstrap

## #6 Testing & Deployment Prep
- [ ] Написать простой тест для view
- [ ] Подготовить README.md с описанием проекта
- [ ] Подумать о деплое (например, на Heroku, PythonAnywhere)