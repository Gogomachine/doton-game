# Doton Game - Полная версия с регистрацией

## Описание
Игра "Doton" - это головоломка, где нужно соединять точки одного цвета. Теперь с полной системой регистрации и сохранением данных на сервере через Render.

## Структура проекта

```
doton/
├── doton 2.3.html          # Фронтенд игры
├── server/                 # Backend сервер
│   ├── server.js          # Express сервер
│   ├── package.json       # Зависимости
│   ├── .env.example       # Пример переменных окружения
│   └── render.yaml        # Конфигурация для Render
└── README.md              # Этот файл
```

## Установка и запуск

### Backend (сервер)

1. Перейдите в папку `server`:
```bash
cd server
```

2. Установите зависимости:
```bash
npm install
```

3. Создайте файл `.env` на основе `.env.example`:
```bash
cp .env.example .env
```

4. Заполните переменные окружения в `.env`:
```
PORT=3000
MONGODB_URI=your-mongodb-connection-string
JWT_SECRET=your-super-secret-jwt-key
```

5. Запустите сервер:
```bash
npm start
# или для разработки с автоперезагрузкой:
npm run dev
```

### Frontend (игра)

1. Откройте файл `doton 2.3.html` в браузере
2. Или используйте локальный сервер:
```bash
# Python
python -m http.server 8000

# Node.js (http-server)
npx http-server
```

3. **ВАЖНО**: Обновите `API_BASE_URL` в файле `doton 2.3.html`:
```javascript
const API_BASE_URL = 'https://your-app-name.onrender.com';
```

## Деплой на Render

### 1. Подготовка MongoDB

1. Создайте бесплатный кластер MongoDB на [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Получите connection string
3. Замените `<password>` на ваш пароль

### 2. Деплой Backend

1. Загрузите папку `server` в GitHub репозиторий
2. Зайдите на [Render.com](https://render.com)
3. Создайте новый Web Service
4. Подключите ваш GitHub репозиторий
5. Настройки:
   - **Name**: `doton-api` (или любое другое)
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
6. Добавьте Environment Variables:
   - `MONGODB_URI` - ваш MongoDB connection string
   - `JWT_SECRET` - случайная строка для JWT токенов
   - `NODE_ENV` - `production`
   - `PORT` - `3000` (Render автоматически устанавливает порт)
7. Нажмите "Create Web Service"
8. Дождитесь деплоя и скопируйте URL (например: `https://doton-api.onrender.com`)

### 3. Обновление Frontend

1. Откройте `doton 2.3.html`
2. Найдите строку:
```javascript
const API_BASE_URL = 'https://your-app-name.onrender.com';
```
3. Замените на ваш URL из Render:
```javascript
const API_BASE_URL = 'https://doton-api.onrender.com';
```

## API Endpoints

### Регистрация
```
POST /api/register
Body: { username, email, password }
```

### Вход
```
POST /api/login
Body: { email, password }
```

### Получить профиль
```
GET /api/profile
Headers: Authorization: Bearer <token>
```

### Обновить профиль
```
PUT /api/profile
Headers: Authorization: Bearer <token>
Body: { nickname?, avatar? }
```

### Обновить статистику
```
PUT /api/stats
Headers: Authorization: Bearer <token>
Body: { score?, bubbles?, hasSeenOnboarding? }
```

## Функции

- ✅ Регистрация и авторизация пользователей
- ✅ Сохранение профилей на сервере
- ✅ Синхронизация статистики игры
- ✅ Сохранение лучших результатов
- ✅ Система пузырьков
- ✅ Fallback на localStorage если сервер недоступен
- ✅ JWT токены для безопасности

## Безопасность

- Пароли хешируются с помощью bcrypt
- JWT токены для аутентификации
- Валидация входных данных
- Защита от SQL injection (MongoDB)

## Технологии

**Backend:**
- Node.js
- Express.js
- MongoDB (Mongoose)
- JWT
- bcryptjs

**Frontend:**
- Vanilla JavaScript
- HTML5 Canvas
- CSS3

## Поддержка

При возникновении проблем проверьте:
1. Правильность MongoDB connection string
2. Правильность API_BASE_URL в фронтенде
3. Логи сервера на Render
4. Консоль браузера для ошибок

## Лицензия

MIT

