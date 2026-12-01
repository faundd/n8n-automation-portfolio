# n8n Automation & AI Integration Portfolio

Коллекция практических сценариев автоматизации на базе **n8n (Self-hosted in Docker)**: от интеграции автономных AI-агентов в Telegram до шлюзов обогащения лидов и пакетной обработки данных.

**Автор:** Андрей Каратеев — Automation & AI Specialist  
**Связаться:** [Telegram](https://t.me/твой_ник)

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-FF6D5A?style=flat-square&logo=n8n)
![Docker](https://img.shields.io/badge/Docker-Self_Hosted-2496ED?style=flat-square&logo=docker)
![Gemini API](https://img.shields.io/badge/AI-Gemini_API-4285F4?style=flat-square&logo=google)
![Telegram API](https://img.shields.io/badge/Bot-Telegram_API-26A5E4?style=flat-square&logo=telegram)

---

## 1. AI-аналитик рекламного трафика в Telegram
**Файл сценария:** [`03-ai-traffic-analyst-bot.json`](./03-ai-traffic-analyst-bot.json)

Интерактивный AI-ассистент для медиабаеров, позволяющий анализировать эффективность рекламных аккаунтов прямо со смартфона без ручной работы с таблицами.

* **Стек:** `n8n`, `AI Agent`, `Google Gemini API`, `Google Sheets Tool`, `Telegram Bot API`, `Cloudflare Tunnel`.
* **Ключевые инженерные решения:**
  * **Tool Calling:** агент самостоятельно определяет, когда необходимо запросить свежие метрики (Spend, Leads, CPL, статус) из Google Таблицы, а когда ответить из контекста диалога.
  * **Изоляция сессий:** динамический `Session ID` на базе `chat.id` разделяет историю переписки для каждого пользователя команды.
  * **UX и защита вывода:** реализована экранная клавиатура (`Reply Keyboard`) для типовых отчетов и регулярное экранирование спецсимволов для безопасной отправки сообщений в режиме `HTML`.

![AI Traffic Analyst Workflow](./03-workflow.png)

---

## 2. Real-time шлюз обогащения лидов и маршрутизации в CRM
**Файл сценария:** [`02-lead-enrichment-crm-gateway.json`](./02-lead-enrichment-crm-gateway.json)

Интеграционный пайплайн для мгновенного приема входящих заявок, обогащения данными из внешних источников и распределения по бизнес-правилам.

* **Стек:** `n8n`, `Webhooks`, `HTTP Request (GET/POST)`, `REST API`, `If / Merge`.
* **Ключевые инженерные решения:**
  * Прием сырых JSON-заявок по вебхуку в реальном времени.
  * Параллельное обогащение данных (геолокация по IP, актуальные курсы валют) через внешние REST API.
  * Условная маршрутизация потоков, нормализация структуры полей и настройка отказоустойчивости (`Retry On Fail`) при передаче в целевую систему.

![Lead Enrichment Workflow](./02-workflow.png)

---

## 3. Пайплайн пакетной обработки и нормализации данных (ETL)
**Файл сценария:** [`01-batch-data-processing.json`](./01-batch-data-processing.json)

Сценарий автоматической очистки, фильтрации и агрегации массивов данных для исключения ручной рутины при подготовке отчетов.

* **Стек:** `n8n`, `Split Out`, `Filter`, `Edit Fields (Set)`, `Aggregate`.
* **Ключевые инженерные решения:**
  * Декомпозиция вложенных массивов на отдельные элементы (`items`) для построчной валидации.
  * Отсеивание дублей и невалидных записей по заданным критериям.
  * Приведение типов данных к единому стандарту и сборка итоговой сводки.

![Batch Processing Workflow](./01-workflow.png)

---

## Как запустить сценарии у себя
1. Скачайте нужный `.json`-файл из этого репозитория.
2. В редакторе **n8n** откройте новый воркфлоу и нажмите **три точки (`...`) → Import from File...**.
3. Подключите свои учетные данные (**Credentials**) для Telegram Bot API, Google Sheets (OAuth2) и Google Gemini API.
