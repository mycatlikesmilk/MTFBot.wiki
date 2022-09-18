# Команды

Описание команд предоставлено в следующем виде:

`/команда [обязательные параметры] <необязательные параметры> (значение параметров по умолчанию)`

<img src="https://cdn-icons-png.flaticon.com/512/5316/5316881.png" width="16" height="16"/> - команда или параметр находится в стадии разработки

## Список команд:

* `/whitelist add [discord_user] [steamid] <force>` - Добавить игрока в Whitelist

#### Опциональные параметры:

* force [true/false] (false) - Добавить игрока в Whitelist, не смотря на то, что игроку запрещен вход в Whitelist

***

* `/whitelist remove [discord_user] <restrict> <reason>` - Удаляет пользователя из Whitelist

#### Опциональные параметры:

* restrict [true/false] (true) - Запретить добавление игрока в Whitelist

* <img src="https://cdn-icons-png.flaticon.com/512/5316/5316881.png" width="16" height="16"/> reason [reason_text] - Причина удаления игрока из Whitelist 