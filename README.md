# Weather Telegram Bot

Telegram-бот на Python, который показывает текущую погоду, прогноз на 5 дней и качество воздуха в выбранном городе.

## Возможности

- 🌤 Текущая погода: температура, ощущается как, влажность, давление, ветер, восход и закат
- 📅 Прогноз на 5 дней: мин/макс температура и описание по дням
- 🌫 Качество воздуха: индекс AQI с расшифровкой уровня
- 🏙 Выбор города из списка (100+ городов России) с пагинацией
- ⭐ Избранные города
- 🔄 Обновление данных по кнопке

## Стек

- Python 3.13+
- python-telegram-bot v22
- OpenWeatherMap API — погода
- IQAir AirVisual API — качество воздуха
- requests, python-dotenv

## Установка

1. Клонируй репозиторий:
   git clone https://github.com/GreenOSlinux/weatherbottelegram.git
   cd weatherbottelegram

2. Создай виртуальное окружение и активируй его:
   python -m venv .venv
   source .venv/bin/activate      # Linux/macOS
   .venv\Scripts\activate         # Windows

3. Установи зависимости:
   pip install python-telegram-bot requests python-dotenv

4. Скопируй .env.example в .env и заполни ключи:
   cp .env.example .env

## Переменные окружения

| Переменная | Где взять |
|---|---|
| TELEGRAM_TOKEN | @BotFather в Telegram |
| OPENWEATHER_API_KEY | openweathermap.org → API keys |
| AIRVISUAL_API_KEY | iqair.com → Dashboard |

Новый ключ OpenWeatherMap активируется в течение 10 минут – 2 часов. Если API возвращает 401, подожди и попробуй снова.

## Запуск

python weatherbot.py

Бот запустится в режиме polling. Открой своего бота в Telegram и отправь /start.


## Лицензия

Использование разрешено, модификация — запрещена. Подробности в файле LICENSE.

## Автор

GreenOSlinux (Pant1fic)
