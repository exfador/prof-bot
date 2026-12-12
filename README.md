![Бот-визитка](https://raw.githubusercontent.com/exfador/exfador/fdb1a880080dd2e3558e6246f057c2256d9ee6ba/assets/cxh-prof-bot.png)

# Заявки на обратную связь в Telegram

Клиент знакомится с условиями работы и просит связаться с ним. Бот передаёт администратору имя пользователя в Telegram.

## От первого сообщения до заявки

1. Клиент отправляет `/start` и видит приветствие.
2. В меню читает условия и запрашивает обратную связь.
3. Администратор получает имя пользователя и может написать ему в Telegram.

> [!NOTE]
> Если у клиента нет имени пользователя, бот объясняет, почему заявка не отправлена. Чтобы продолжить, клиенту нужно указать username в Telegram.

## Технологии

Бот написан на Python с aiogram и aiosqlite. В [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/text-app-py-f579.svg" alt="app.py" align="absmiddle">](app.py) находятся обработчики меню, регистрация пользователей и проверка частоты обращений. В каталоге [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/text-image-019e.svg" alt="image" align="absmiddle">](image/) лежат изображения для сообщений.
