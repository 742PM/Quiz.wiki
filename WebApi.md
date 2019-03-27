# WebApi
REST клиент для ComplexityBot.
Также доступна swagger документация по `hostname/index.html`

### Возвращает список всех тем.
```http
GET /api/topics
```

### Возвращает всех список уровней в теме.
```http
GET /api/{topicId}/levels
```

### Возвращает список уровней в теме доступных юзеру.
```http
GET /api/{userId}/{topicId}/availableLevels
```

### Возвращает прогресс пользователя по текущему Level.
```http
GET /api/{userId}/{topicId}/{levelId}/currentProgress
```

### Получить информацию о задании.
```http
GET /api/{userId}/{topicId}/{levelId}/task
```

### Возвращает информацию о уровне из такого же состояния (тема + уровень).
```http
GET /api/{userId}/nextTask
```

### Выдает подсказку на заданный уровень.
```http
GET /api/{userId}/hint
```

### Отправить ответ на сервер.
```http
POST /api/{userId}/sendAnswer
```