# Task Tracker API

Простой **REST API** для управления задачами.  
Проект для портфолио **Junior C# Developer** (удалённая работа в США).

## Особенности
- Создание и получение задач
- SQLite + Entity Framework Core 8
- Swagger UI для тестирования

## Технологии
- **C# .NET 8.0**
- **ASP.NET Core Web API**
- **Entity Framework Core 8.0.10**
- **SQLite**
- **Swagger (Swashbuckle 6.5.0)**

## Запуск
```bash
dotnet run
Откройте: https://localhost:7xxx/swagger
Эндпоинты

МетодURLОписаниеGET/api/TasksВсе задачиPOST/api/TasksСоздать задачуGET/api/Tasks/{id}По ID
Пример POST:
json{
  "title": "Изучить C#",
  "description": "Для резюме",
  "isCompleted": false
}
Swagger UI