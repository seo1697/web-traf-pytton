# WebTrafficGenerator
Многопоточное приложение для имитации поведения пользователей в интернете с использованием прокси-серверов.

## Установка

### 1. Клонирование репозитория
```bash
git clone <repository-url>
cd traffic-simulator
```

###  2. Создание виртуального окружения (рекомендуется)
```bash
# Для Windows
python -m venv venv
venv\Scripts\activate

# Для Linux/Mac
python3 -m venv venv
source venv/bin/activate
```

### 3. Установка зависимостей
```bash
pip install -r requirements.txt
```

### 4. Установка браузеров для Playwright
```bash
python -m playwright install chromium
```

## Быстрый старт
### 1. Создание конфигурационного файла

Создайте файл config.xml:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<config>
    <Application>
        <count-thread>3</count-thread>
        <count-users>10</count-users>
        <log>traffic-simulation.log</log>
    </Application>
    <Worker>
        <target-url>example.com</target-url>
        <phrases>
            <phrase>тестовый запрос 1</phrase>
            <phrase>тестовый запрос 2</phrase>
        </phrases>
        <proxies>
            <proxy>
                <url>51.158.68.133</url>
                <port>8811</port>
                <login></login>
                <password></password>
            </proxy>
        </proxies>
        <min-timeout>60</min-timeout>
        <max-timeout>180</max-timeout>
    </Worker>
</config>
```

### 2. Запуск приложения
```bash
python main.py --setting config.xml
```

## Конфигурация
### Секция Application
| Параметр      | Тип      | Обязательный |	Описание	                  | Пример      |
|---------------|----------|--------------|----------------------------------|-------------|
| count-thread  | integer  | ✅	       | Количество одновременных потоков | 3           |
| count-users   | integer  | ✅	       | Общее количество пользователей   | 10          |
| log	         | string	| ❌	           | Файл для логирования	          | traffic.log |
### Секция Worker
| Параметр	   | Тип	      | Обязательный |	Описание                  | Пример               |
|-------------|--------------|--------------|----------------------------|----------------------|
| target-url  | string	      | ✅	         | Целевой домен              | example.com          |
| phrases	   | list[string] |	✅           | Поисковые фразы            | ["займы", "кредиты"] |
| proxies	   | list[object] |	❌	         | Список прокси              | см. ниже             |
| min-timeout | integer      |	✅	         | Мин. время на сайте (сек)  |	60                   |
| max-timeout | integer      |	✅	         | Макс. время на сайте (сек) |	180                  |

#### Настройка прокси
```xml
<proxies>
    <proxy>
        <url>proxy.example.com</url>
        <port>8080</port>
        <login>username</login>      <!-- Опционально -->
        <password>password</password> <!-- Опционально -->
    </proxy>
</proxies>
```

### Форматы файлов
Поддерживаемые форматы:
- XML (рекомендуется)
- JSON

Пример JSON конфига:
```json
{
  "Application": {
    "count-thread": 3,
    "count-users": 10,
    "log": "traffic.log"
  },
  "Worker": {
    "target-url": "example.com",
    "phrases": ["фраза 1", "фраза 2"],
    "proxies": [{
      "url": "proxy.example.com",
      "port": 8080,
      "login": "user",
      "password": "pass"
    }],
    "min-timeout": 60,
    "max-timeout": 180
  }
}
```


## Использование
Базовые команды:
```bash
# Запуск с XML конфигом
python main.py --setting config.xml

# Запуск с JSON конфигом
python main.py --setting config.json

# Запуск с подробным выводом
python main.py --setting config.xml --verbose

# Просмотр помощи
python main.py --help
```

#### Параметры командной строки:
| Параметр    | Сокращение | Обязательный | Описание                  |
|-------------|------------|--------------|---------------------------|
| --setting   | -s         | ✅           | Путь к файлу конфигурации |
| --verbose   | -v         | ❌            | Подробный вывод в консоль |


## Примеры конфигураций
### Минимальная конфигурация:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<config>
    <Application>
        <count-thread>2</count-thread>
        <count-users>5</count-users>
    </Application>
    <Worker>
        <target-url>example.com</target-url>
        <phrases>
            <phrase>тестовая фраза</phrase>
        </phrases>
        <min-timeout>30</min-timeout>
        <max-timeout>60</max-timeout>
    </Worker>
</config>
```

#### Конфигурация с прокси:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<config>
    <Application>
        <count-thread>3</count-thread>
        <count-users>15</count-users>
        <log>proxy-traffic.log</log>
    </Application>
    <Worker>
        <target-url>sps-sng.ru</target-url>
        <phrases>
            <phrase>займы онлайн</phrase>
            <phrase>микрокредиты</phrase>
            <phrase>деньги срочно</phrase>
        </phrases>
        <proxies>
            <proxy>
                <url>51.158.68.133</url>
                <port>8811</port>
            </proxy>
            <proxy>
                <url>193.201.227.200</url>
                <port>8080</port>
            </proxy>
        </proxies>
        <min-timeout>45</min-timeout>
        <max-timeout>120</max-timeout>
    </Worker>
</config>
```


## Решение проблем
### Частые ошибки:
 - "Timeout exceeded":
 -- Увеличьте таймауты в конфиге
 -- Проверьте работоспособность прокси
 - Прокси не работают:
 -- Используйте платные прокси для стабильности
 -- Добавьте несколько резервных прокси
 - Браузер не запускается
```bash
python -m playwright install
```
- Ошибки зависимостей
```bash
pip install --upgrade -r requirements.txt
```


## Мониторинг работы

### Приложение выводит в консоль:
- Прогресс выполнения
- Количество активных потоков
- Обработанных пользователей
- Ошибки и предупреждения

### Логи сохраняются в указанный файл в формате:
```text
2024-01-15 10:30:45 [INFO] [UserSimulator-1] - Сообщение
2024-01-15 10:30:46 [ERROR] [UserSimulator-2] - Ошибка
```
