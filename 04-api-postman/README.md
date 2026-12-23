# Тестирование API в Postman: Swagger Petstore

**Объект тестирования:** https://petstore.swagger.io/ (учебный REST API)
**Файл коллекции:** [Petstore.postman_collection.json](Petstore.postman_collection.json). Импортируется в Postman через **Import**.

## Структура коллекции

| Папка | Запросы |
|---|---|
| **pet** | POST /pet, GET /pet/{petId}, PUT /pet, GET /pet/findByStatus, POST /pet/{petId} (form data), POST /pet/{petId}/uploadImage, DELETE /pet/{petId}, GET /pet/{petId} после удаления (негативная проверка, 404) |
| **store** | GET /store/inventory, POST /store/order, GET /store/order/{orderId}, DELETE /store/order/{orderId} |
| **user** | POST /user, POST /user/createWithList, POST /user/createWithArray, GET /user/login, GET /user/{username}, PUT /user/{username}, GET /user/logout, DELETE /user/{username} |

## Переменные коллекции

| Переменная | Значение | Зачем |
|---|---|---|
| `baseUrl` | https://petstore.swagger.io/v2 | Базовый адрес: можно переключить сервер в одном месте |
| `petId` | 19921992 | ID тестового питомца для цепочки запросов |
| `petName` | Rex | Кличка для проверки ответа |
| `orderId` | 5 | ID тестового заказа |
| `username` | anna_qa_test | Имя тестового пользователя |

## Автотесты

В каждом запросе проверяются:
- статус-код ответа (200, а для удалённого питомца — 404);
- время ответа меньше 2000 мс.

Дополнительно проверяются данные в ответе: кличка созданного питомца, совпадение ID, обновлённый статус и то, что поиск по статусу возвращает массив.

## Результат прогона

Запуск через Collection Runner: **20 запросов, 44 теста, все прошли**.

> Пароль `Test12345` в теле запросов user — это тестовые данные учебного API, а не настоящий пароль.
