# Website Builder API

Backend для конструктора сайтов - простой API для создания и управления веб-сайтами.

## 🚀 Запуск

```bash
npm install
npm start
```

Сервер запустится на `http://localhost:3000`

## 📋 Основной функционал

- Регистрация и авторизация пользователей
- Создание и редактирование проектов сайтов
- Управление страницами и контентом
- Загрузка изображений
- Публикация готовых сайтов

## 🗄 База данных

### Основные таблицы:

**Users** - пользователи системы
```
id, email, password, name, created_at
```

**Projects** - проекты сайтов
```
id, user_id, name, subdomain, settings, created_at
```

**Pages** - страницы сайта
```
id, project_id, name, slug, content, is_published
```

**Media** - загруженные файлы
```
id, user_id, filename, file_path, file_size
```

## 🛣 API Маршруты

### Авторизация
```
POST /api/auth/register    # Регистрация
POST /api/auth/login       # Вход
```

### Проекты
```
GET    /api/projects       # Список проектов
POST   /api/projects       # Создать проект
GET    /api/projects/:id   # Получить проект
PUT    /api/projects/:id   # Обновить проект
DELETE /api/projects/:id   # Удалить проект
```

### Страницы
```
GET    /api/projects/:id/pages        # Страницы проекта
POST   /api/projects/:id/pages        # Создать страницу
PUT    /api/projects/:id/pages/:page  # Обновить страницу
DELETE /api/projects/:id/pages/:page  # Удалить страницу
```

### Медиа
```
POST   /api/media/upload   # Загрузить файл
GET    /api/media          # Список файлов
DELETE /api/media/:id      # Удалить файл
```

## 🔧 Технологии

- Node.js + Express.js
- PostgreSQL
- JWT для авторизации
- Multer для загрузки файлов

## 📁 Структура

```
src/
├── controllers/    # Обработчики запросов
├── models/         # Модели БД
├── routes/         # Маршруты API
├── middleware/     # Промежуточные функции
└── utils/          # Вспомогательные функции
```

## ⚙️ Настройка

Создайте `.env` файл:
```env
PORT=3000
DB_HOST=localhost
DB_NAME=website_builder
DB_USER=postgres
DB_PASSWORD=password
JWT_SECRET=your-secret-key
```