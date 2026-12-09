# блакнот 12 / блакнот 13

Два C#-проекта:

- **блакнот 12** — Windows Forms приложение (система автосервиса с ролями: супер админ / админ / пользователь), .NET Framework 4.7.2, MySQL.
- **блакнот 13** — ASP.NET Core Razor Pages приложение, .NET 8.

## Запуск

Откройте соответствующий `.sln` / `.csproj` в Visual Studio и соберите проект.
Для `блакнот 12` требуется работающий MySQL-сервер и корректная строка подключения в `Db.cs` (по умолчанию: `Server=localhost;Database=auto_service_db;Uid=root;Pwd=root`).