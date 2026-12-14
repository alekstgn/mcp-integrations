# mcp-integrations

MCP-интеграции рабочего пространства: **база знаний Yonote** и **автоматизация GitHub**.

Решение собирает материалы проекта в структурированную базу знаний и публикует
репозитории с оформлением — через MCP-инструменты, без ручного копирования.

## Архитектура

```
Агент (Codex / драйвер MCP)
   │  инструменты по задаче
   ├── yonote-mcp (STDIO)  ──API──▶  Yonote: коллекции и страницы
   └── GitHub MCP (HTTP)   ──API──▶  GitHub: репозитории, файлы, профиль
```

- **yonote-mcp** — общественный MCP-сервер Yonote (STDIO): 56+ инструментов
  (документы, коллекции, комментарии, шаринг, ревизии)
- **GitHub MCP** — официальный сервер (Streamable HTTP): репозитории, файлы, профиль

## База знаний Yonote

Коллекция «Quiet Light — база знаний»: шесть страниц — Обзор, Решения, Файлы,
Инструкции, Проверки, Портфолио. Созданы и перечитаны MCP-инструментами
(`collections_create`, `documents_create`, `documents_info`).

- [Обзор — база знаний Yonote](https://zerocoder-alexey.yonote.ru/doc/gEvyxKRFHc)
- [Портфолио проекта](https://zerocoder-alexey.yonote.ru/doc/PQ0tUnkwuc)

Содержание: задача, решения с причинами, файлы и назначение, инструкции запуска,
проверки результата, витрина проекта.

## GitHub

- Репозиторий решения: [quiet-light-lead-desk](https://github.com/alekstgn/quiet-light-lead-desk)
- Профиль с README: [github.com/alekstgn](https://github.com/alekstgn)
- Проверка записи: `docs/mcp-check.md` (создано через GitHub MCP, перечитано)

## Конфигурация

Yonote (STDIO):
```bash
node dist/index.js --token <YONOTE_API_TOKEN> --project <пространство>
```

GitHub (Streamable HTTP, `~/.codex/config.toml`):
```toml
[mcp_servers.github]
url = "https://api.githubcopilot.com/mcp/"
bearer_token_env_var = "GITHUB_PAT_TOKEN"
```
Секрет — в переменной окружения; в конфиге только её имя.

## Структура

```
docs/VERIFICATION.md      — результаты приёмки интеграций
docs/config-example.toml  — пример конфигурации GitHub MCP
docs/mcp-check.md         — журнал проверки записи GitHub MCP
docs/screenshots/         — Yonote и GitHub, как это выглядит
```
