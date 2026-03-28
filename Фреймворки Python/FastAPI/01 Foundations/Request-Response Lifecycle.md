# Request-Response Lifecycle

Теги: #fastapi #concept #lvl/junior

1. Запрос приходит в Uvicorn.
2. Передаётся в ASGI app.
3. Матчится маршрут.
4. Строится dependency graph.
5. Валидируются входные данные.
6. Вызывается endpoint.
7. Сериализуется response.
8. Закрываются `yield`-dependencies.
