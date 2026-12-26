# ecosint
EcoSint
Отдельный OSINT-проект: полное OSINT-меню (48 функций) + парсер
(whois / ip / subdomain / dump / admin). Своя БД, настройки, словари и импорт целей.
TG-канал: @chanelllgg — обновления выходят первыми.
Запуск
```
python launcher.py
```
или
```
python main.py
```
Первый запуск
Без настроек софт в меню не пускает. При первом запуске открывается мастер:
wordlist поддоменов, wordlist админ-путей, папка дампов, таймаут,
потоки subdomain, потоки admin. Enter — оставить значение по умолчанию.
После сохранения в `settings.json` ставится `first_run_done: true`.
Потом настройки открываются в любое время через `[6] Настройки`,
а `[7] Мастер настройки заново` запускает мастер повторно.
Функции
OSINT — полное меню из 48 функций (номер, email, ФИО, никнейм, пароль,
авто/VIN, Telegram, ВК, Instagram, TikTok, BIN, паспорт, Одноклассники,
ИНН, СНИЛС, IP, MAC, GitHub, Wikipedia, Steam, Pikabu, Minecraft, HLR,
WhatsApp, Viber, Skype, домен, Google Dorks, портсканер, координаты,
EXIF, компании, рейсы, самолёт, SMTP-валидатор, мейлер, SMS-бомбер,
HTML dumper, web crawler, очистка/создание БД, обфускатор,
деобфускатор, проверка ссылок (VT), получить прокси, досье TXT/HTML/PDF).
Внутри уже с фиксами: кросс-поиск по номеру/нику, SMTP-мейлер,
источники прокси.
Парсер (whois / ip / subdomain / dump / admin)
Импорт целей (targets.txt → БД)
Список целей
История сканов
Настройки
Мастер настройки заново
Свои данные
`ecosint.db` — БД (Target, Scan)
`settings.json` — настройки проекта
`targets.txt` — список целей для импорта
`wordlists/subdomains.txt` — словарь поддоменов
`wordlists/admin.txt` — словарь админ-путей
`dumps/` — сохранённые HTML-дампы
`config.py` — User-Agent и URL ip-api
Каждый результат сохраняется в историю сканов (`Scan`).
Lite
Один файл со всеми функциями: `ecosint_lite.py` — запускается как `python ecosint_lite.py`.
