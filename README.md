# API блоговой платформы

REST API для статей (вариант 4). Стек: Node.js, Express.js, Mongoose, MongoDB.

## Что нужно заранее

- Node.js и npm
- Локальный MongoDB. Служба `MongoDB` должна быть запущена. Сервер слушает `127.0.0.1:27017`.

Базу отдельно создавать не нужно. При первой записи статьи Mongoose создаст базу `blog` и коллекцию `articles`.

Строка подключения задаётся в `.env`:

```
MONGODB_URI=mongodb://127.0.0.1:27017/blog
```

Имя базы — это последний сегмент адреса, `blog`.

## Установка и запуск

В папке `lab8`:

```bash
npm install
copy .env.example .env
npm run dev
```

Сервер откроется на http://localhost:5000.

Обычный запуск без автоперезапуска:

```bash
npm start
```

Остановка — Ctrl+C в терминале.

## Эндпоинты

| Метод | URL | Назначение |
| --- | --- | --- |
| GET | /api/articles | список статей |
| GET | /api/articles/:id | одна статья |
| POST | /api/articles | создать статью |
| PUT | /api/articles/:id | обновить статью |
| DELETE | /api/articles/:id | удалить статью |

Тело создания и обновления:

```json
{
  "title": "Рассвет над облаками",
  "content": "Мы вышли на хребет ещё до рассвета.",
  "author": "Ульяна"
}
```

Поля `title` и `content` обязательны. `author` можно не передавать.

Проверять запросы удобно в Postman или Insomnia: метод, адрес `http://localhost:5000/api/articles`, для POST и PUT заголовок `Content-Type: application/json` и тело выше. Идентификатор для GET, PUT и DELETE берётся из поля `_id` ответа.
