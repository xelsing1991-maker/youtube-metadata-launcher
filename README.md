# Лаунчер метаданных YouTube · YouTube Metadata Launcher

🎬 **YouTube Metadata Launcher** — локальный Python-лаунчер для подготовки YouTube-видео: генерация заголовков, описаний, хэштегов, тегов, превью и массовое обновление роликов через YouTube API.

## ✨ Возможности

- 🧠 Генерация SEO-метаданных через OpenAI или Ollama.
- 📦 Работа с несколькими data-pack проектами.
- 📝 Создание заголовка, описания, хэштегов и ключевых слов по строгому пайплайну.
- 🖼️ Генерация YouTube-превью через OpenAI Image API.
- ✅ Проверка структуры данных, лимитов YouTube и качества результата.
- 🚀 Массовое обновление метаданных и публикация видео через YouTube API.
- 🧾 HTML/JSON отчеты по запускам в локальной истории.

## 📦 Проекты данных

Названия проектов в `data/` используются как стабильные заголовки паков:

| Папка | Заголовок проекта | Для чего |
| --- | --- | --- |
| `data/bf6` | Battlefield 6 | Гайды, настройки, мультиплеер и оптимизация BF6 |
| `data/cs2` | Counter-Strike 2 | Гайды, раскидки, настройки и тактика CS2 |
| `data/roblox` | Roblox VPN | VPN-подключение для Roblox |
| `data/router-vpn-zm` | Keenetic WireGuard VPN | Настройка WireGuard VPN на роутерах Keenetic |
| `data/vpn-groza` | VPN GROZA | VLESS VPN для Android, iPhone и приложений |
| `data/vpn-raketa` | VPN RAKETA | VPN для Android, iPhone, Windows и QR-подключения |

В каждом проекте должны быть файлы:

- `titles.txt` — варианты заголовков, по одному на строку.
- `description.txt` — базовый текст описания.
- `hashtags.txt` — хэштеги через запятую или по строкам.
- `keywords.txt` — ключевые слова через запятую.

## Установка

В PowerShell из папки для проектов выполните

```powershell
git clone https://github.com/xelsing1991-maker/youtube-metadata-launcher.git
cd youtube-metadata-launcher
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip install google-auth-oauthlib
```

В Linux и macOS создайте окружение через `python3 -m venv .venv`, активируйте его командой `source .venv/bin/activate` и выполните обе команды установки пакетов.

[generate_metadata.py](generate_metadata.py) импортирует `InstalledAppFlow` при загрузке модуля. Пакет `google-auth-oauthlib` отсутствует в [requirements.txt](requirements.txt), поэтому он устанавливается отдельно. Если не активируете окружение, вызывайте `.\.venv\Scripts\python.exe` вместо `python` во всех командах Windows.

## 🔐 Настройка авторизации

Секреты не хранятся в репозитории. Добавьте их локально после установки:

1. Создайте папку `credentials/`.
2. Скачайте OAuth client JSON в Google Cloud Console.
3. Положите файл как `credentials/client_secret.json`.
4. Для генерации через OpenAI задайте ключ в текущем сеансе PowerShell 7.

```powershell
$env:OPENAI_API_KEY = Read-Host "Ключ OpenAI" -MaskInput
```

При первой публикации YouTube откроет OAuth-авторизацию, после чего локально появится `credentials/credentials.json`. Эта папка добавлена в `.gitignore`.

## ⚙️ Конфигурация

Главный конфиг лежит в `config/config.json`.

Что обычно менять:

- `paths.data_folder` — папка проекта данных.
- `metadata.referral_link` — ссылка или хвост описания.
- `llm.provider` — `openai` или `ollama`.
- `llm.openai_model_name` — модель для генерации текста.
- `image_generation.model`, `size`, `quality` — настройки превью.

Для локальной генерации текста выберите `"provider": "ollama"` в секции `llm` и укажите имя установленной модели из `ollama list`.

```powershell
$env:OLLAMA_URL = "http://127.0.0.1:11434"
$env:OLLAMA_MODEL = Read-Host "Имя модели Ollama"
```

Функция `load_config` подставляет значения `OLLAMA_URL` и `OLLAMA_MODEL` поверх `llm.ollama_url` и `llm.model_name`. Для OpenAI используются `OPENAI_API_KEY`, `OPENAI_BASE_URL` и `OPENAI_MODEL`. Выбор Ollama относится к генерации текста. Создание PNG в [launcher.py](launcher.py) использует отдельный запрос к API изображений OpenAI.

## ▶️ Запуск

Основная точка входа:

```bash
python launcher.py
```

В меню можно:

- выбрать data-pack;
- проверить конфигурацию;
- сгенерировать тестовые метаданные;
- обработать плейлист;
- очистить локальные OAuth-файлы;
- запустить генерацию превью.

## 🖼️ Генерация превью

Сначала подготовьте промпт и параметры без вызова API изображений. Флаг `--dry-run` в этом примере относится к генерации превью.

```bash
python launcher.py --generate-preview --data-folder data/router-vpn-zm --preview-topic "VPN для Keenetic WireGuard" --thumbnail-text "Keenetic + VPN" --dry-run
```

Следующая команда отправляет запрос на создание изображения. Он может быть платным.

```bash
python launcher.py --generate-preview --data-folder data/vpn-raketa --preview-topic "VPN для Android и iPhone" --thumbnail-text "VPN за 5 минут"
```

В `generated_previews/` у файлов одного запуска общие отметка времени и часть имени. В обоих режимах сохраняются `.prompt.txt` с промптом и `.json` с параметрами. После успешной генерации появляется также `.png`. Расположение задаёт `image_generation.output_dir`.

## 🧩 Промпты LLM

Промты лежат в `config/prompts/`:

- `stage_title.prompt.txt` — заголовок.
- `stage_description.prompt.txt` — описание.
- `stage_hashtags_keys.prompt.txt` — хэштеги и промежуточные ключи.
- `stage_keywords.prompt.txt` — финальные keywords.

Сначала формируется заголовок, затем описание. Из них модель получает хэштеги и промежуточные фразы для итогового списка ключевых слов.

## 🗂️ Основные файлы

- `launcher.py` — меню, генерация, публикация, превью.
- `generate_metadata.py` — загрузка конфига и YouTube OAuth.
- `quality_checks.py` — проверки данных и результата.
- `fuzzy_utils.py` — дедупликация и похожесть строк.
- `config/config.json` — настройки без секретов.
- `data/<project>/` — проекты данных.
- `credentials/` — локальные OAuth-файлы, не коммитятся.

## Локальные данные

Храните отдельно от публичной части проекта следующие файлы и каталоги.

- `credentials/`
- `generated_previews/`
- `history_reports/`
- `.env`
- API-ключей в `config/config.json`
