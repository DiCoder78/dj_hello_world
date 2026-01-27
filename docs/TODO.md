# TODO List for Django Learning Project

## Phase 1: Setup & Foundation
- [ ] Установить Python, pip, virtualenv
- [ ] Создать и активировать виртуальное окружение
- [ ] Установить Django (`pip install django`)
- [ ] Создать новый проект Django (`django-admin startproject mysite`)
- [ ] Запустить development server (`python manage.py runserver`)
- [ ] Изучить структуру проекта (settings.py, urls.py, wsgi/asgi.py)

## Phase 2: First App & Basic Views
- [ ] Создать первое приложение (`python manage.py startapp polls`)
- [ ] Создать простую view (например, приветствие)
- [ ] Сопоставить URL с view (`urls.py`)
- [ ] Настроить маршрутизацию между проектом и приложением
- [ ] Добавить статическую страницу (HTML шаблон)

## Phase 3: Models & Database
- [ ] Определить модель данных (например, Article, User)
- [ ] Выполнить миграции (`makemigrations`, `migrate`)
- [ ] Изучить и использовать Django Admin
- [ ] Добавить/редактировать записи через админку

## Phase 4: Templates & Frontend Basics
- [ ] Подключить HTML-шаблоны
- [ ] Передать данные из view в шаблон
- [ ] Использовать шаблонный язык Django (переменные, циклы, условия)
- [ ] Сделать список записей (например, список статей)

## Phase 5: Forms & User Input
- [ ] Создать Django Form
- [ ] Обработать отправку формы
- [ ] Сохранить данные формы в модель
- [ ] Валидация данных формы

## Phase 6: Advanced Features (Optional for Portfolio)
- [ ] Добавить регистрацию/аутентификацию пользователей
- [ ] Использовать встроенные возможности авторизации (login, logout)
- [ ] Добавить CRUD операции (Create, Read, Update, Delete) для модели
- [ ] Сделать стилизацию с помощью CSS или Bootstrap

## Phase 7: Testing & Deployment Prep
- [ ] Написать простой тест для view
- [ ] Настроить `.gitignore`
- [ ] Подготовить README.md с описанием проекта
- [ ] Подумать о деплое (например, на Heroku, PythonAnywhere)
