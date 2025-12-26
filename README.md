Я помогу вам запустить проект шаг за шагом. Вот полная инструкция:

## 1. Откройте терминал/командную строку

Найдите терминал в вашей системе:

- **Windows:** PowerShell или CMD
- **Mac/Linux:** Terminal

## 2. Перейдите в папку проекта

В терминале выполните:

```bash
# Перейдите в папку, где лежит файл manage.py
cd путь/к/вашему/проекту

# Проверьте, что вы в правильной папке
ls -la  # (для Mac/Linux)
# или
dir     # (для Windows)
```

Вы должны увидеть файлы: `manage.py`, `pyproject.toml`, `core/`, `task/`

## 3. Создайте виртуальное окружение (если еще нет)

```bash
# Создайте виртуальное окружение
python -m venv .venv

# Активируйте его:
# Для Windows:
.venv\Scripts\activate
# Для Mac/Linux:
source .venv/bin/activate
```

## 4. Установите зависимости

```bash
# Установите uv (если нет) или используйте pip
pip install django djangorestframework django-filter
```

## 6. Удалите старые миграции и создайте новые

```bash
# Удалите старую миграцию
rm -f task/migrations/0001_initial.py

# Для Windows используйте:
# del task\migrations\0001_initial.py

# Создайте новые миграции
python manage.py makemigrations

# Примените миграции
python manage.py migrate
```

## 7. Создайте суперпользователя (опционально)

```bash
python manage.py createsuperuser
# Следуйте инструкциям на экране
```

## 8. Запустите сервер

```bash
python manage.py runserver
```

Вы должны увидеть:

```
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).
December 26, 2025 - 08:00:00
Django version 5.2.9, using settings 'core.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.
```

## 9. Откройте браузер и проверьте

1. **API:** http://127.0.0.1:8000/api/tasks/
2. **Админка:** http://127.0.0.1:8000/admin/

## 10. Быстрая проверка через терминал

Откройте новый терминал (не останавливая сервер):

```bash
# Проверка GET запроса
curl http://127.0.0.1:8000/api/tasks/

# Создание задачи
curl -X POST http://127.0.0.1:8000/api/tasks/ \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Тестовая задача",
    "description": "Проверка работы API",
    "status": "pending",
    "priority": "medium"
  }'
```

## Если возникают ошибки:

### Ошибка: "ModuleNotFoundError: No module named 'rest_framework'"

```bash
pip install djangorestframework
```

### Ошибка: "App 'task' not found"

Убедитесь, что в `core/settings.py` есть:

```python
INSTALLED_APPS = [
    # ...
    'rest_framework',
    'task',  # должно быть здесь
]
```

### Ошибка: "Port 8000 is already in use"

```bash
python manage.py runserver 8001
# затем откройте http://127.0.0.1:8001/api/tasks/
```

## Краткая шпаргалка по командам:

```bash
# 1. Активировать окружение
source .venv/bin/activate  # Mac/Linux
.venv\Scripts\activate     # Windows

# 2. Перейти в папку проекта
cd /путь/к/project

# 3. Запустить сервер
python manage.py runserver

# 4. Остановить сервер
Ctrl+C  # в терминале где запущен сервер

# 5. Деактивировать окружение
deactivate
```

## Для тех, у кого проблемы с терминалом:

Если терминал сложно использовать, можно сделать так:

1. Создайте файл `run.bat` (Windows) или `run.sh` (Mac/Linux) в корне проекта:

**run.bat (Windows):**

```bat
@echo off
.venv\Scripts\activate
python manage.py runserver
pause
```

**run.sh (Mac/Linux):**

```bash
#!/bin/bash
source .venv/bin/activate
python manage.py runserver
```

2. Дважды кликните на файл, чтобы запустить

**Сервер запущен успешно, если видите:** `Starting development server at http://127.0.0.1:8000/`
