# IronLog MCP Server (`ru.ironlog/fitness-tools`)

Официальный публичный **read-only MCP-сервер** проекта [IronLog](https://ironlog.ru/) — русскоязычного дневника силовых тренировок, питания, замеров и анализов (Android APK `com.art.ironlog`, Wear OS и веб-версия PWA).

- **Remote MCP (Streamable HTTP):** `https://ironlog.ru/mcp`
- **Official MCP Registry:** `ru.ironlog/fitness-tools@1.0.0` (`status: active`)
- **Glama Connector:** `https://glama.ai/mcp/connectors/ru.ironlog/fitness-tools`
- **Discovery Manifest:** `https://ironlog.ru/.well-known/mcp.json`
- **A2A Agent Card:** `https://ironlog.ru/.well-known/agent-card.json`
- **OpenAPI 3.1 Spec:** `https://ironlog.ru/openapi-ai.json`
- **LLM Knowledge Base:** `https://ironlog.ru/llms.txt` · `https://ironlog.ru/llms-full.txt`
- **Clean Markdown Mode:** добавьте `Accept: text/markdown` или `.md` к любому публичному URL (например, `https://ironlog.ru/tools/kalkulyator-1pm.md`)

> Без регистрации, без API-ключей, строго read-only и без персональных данных (152-ФЗ). Расчёты носят справочный характер и не являются медицинской консультацией.

---

## Подключение за 10 секунд

### Cursor / VS Code / Windsurf (`mcp.json`)

```json
{
  "mcpServers": {
    "ironlog": {
      "type": "http",
      "url": "https://ironlog.ru/mcp"
    }
  }
}
```

### Claude Code / MCP CLI

```bash
claude mcp add --transport http ironlog https://ironlog.ru/mcp
```

### Быстрая проверка через `curl`

```bash
curl -sS -X POST https://ironlog.ru/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"calculate_1rm","arguments":{"weight":100,"reps":5}}}'
```

---

## Доступные инструменты (9 read-only tools)

| Инструмент | Описание | Онлайн-версия |
|---|---|---|
| `calculate_1rm` | Одноповторный максимум (1ПМ) по формулам Эпли и Бжицки + таблица рабочих весов на 1–12 повторений | [ironlog.ru/tools/kalkulyator-1pm](https://ironlog.ru/tools/kalkulyator-1pm) |
| `calculate_plates_and_warmup` | Раскладка блинов на сторону грифа (20/15/10 кг) и схема разминочных подходов | [ironlog.ru/tools/kalkulyator-blinov-i-razminki](https://ironlog.ru/tools/kalkulyator-blinov-i-razminki) |
| `calculate_kbzhu` | Расчёт BMR (Миффлин–Сан Жеор / Кэтч–МакАрдл), TDEE, целевых калорий и БЖУ | [ironlog.ru/tools/kalkulyator-kbzhu](https://ironlog.ru/tools/kalkulyator-kbzhu) |
| `calculate_strength_score` | Коэффициенты силы DOTS, IPF GL и Wilks по полу, собственному весу и результату | [ironlog.ru/tools/kalkulyator-wilks-dots](https://ironlog.ru/tools/kalkulyator-wilks-dots) |
| `calculate_egfr` | Справочный расчёт СКФ по CKD-EPI 2021 (креатинин, цистатин C и комбинированная) | [ironlog.ru/tools/skf-kreatinin-cistatin](https://ironlog.ru/tools/skf-kreatinin-cistatin) |
| `calculate_half_life` | Математический расчёт периода полувыведения $T_{1/2}$, времени плато и накопления | [ironlog.ru/tools/period-poluvyvedeniya](https://ironlog.ru/tools/period-poluvyvedeniya) |
| `convert_lab_units` | Перевод единиц лабораторных анализов (ммоль/л ↔ мг/дл, г/л ↔ г/дл, мкмоль/л и др.) | [ironlog.ru/tools/edinicy-analizov](https://ironlog.ru/tools/edinicy-analizov) |
| `search_ironlog_content` | Поиск по научно обоснованным гайдам, статьям блога (100+ материалов) и калькуляторам | [ironlog.ru/guides](https://ironlog.ru/guides) |
| `ask_ironlog_agent` | Официальный ИИ-консультант IronLog (A2A) с ответами строго по справочнику фактов | [ironlog.ru](https://ironlog.ru/) |

## MCP Resources (4 ресурса)

- `ironlog://llms.txt` — краткий фактологический справочник IronLog
- `ironlog://llms-full.txt` — полная база знаний, FAQ и актуальный список статей блога
- `ironlog://tools` — JSON-каталог всех 7 калькуляторов
- `ironlog://guides` — JSON-каталог гайдов и статей

---

## REST / OpenAPI & Google A2A

Те же калькуляторы доступны напрямую по REST без MCP-клиента (описание в [openapi-ai.json](https://ironlog.ru/openapi-ai.json)):

- `POST https://ironlog.ru/api/public/tools/1rm`
- `POST https://ironlog.ru/api/public/tools/plates`
- `POST https://ironlog.ru/api/public/tools/kbzhu`
- `POST https://ironlog.ru/api/public/tools/strength-score`
- `POST https://ironlog.ru/api/public/tools/egfr`
- `POST https://ironlog.ru/api/public/tools/half-life`
- `POST https://ironlog.ru/api/public/tools/lab-units`
- `GET https://ironlog.ru/api/public/search?q=прогрессия`
- `POST https://ironlog.ru/api/public/a2a` (JSON-RPC `message/send` или `{ "question": "..." }`)

## Лимиты и приватность

- Калькуляторы, поиск и MCP-ресурсы: до **60 запросов/мин** с IP.
- LLM-инструмент `ask_ironlog_agent` / `/api/public/a2a`: до **20 запросов/час** с IP.
- Сервер не принимает и не хранит персональные данные, аккаунты или медицинские записи.
- **Важно:** IronLog ([ironlog.ru](https://ironlog.ru/), Android-пакет `com.art.ironlog`, APK с официального сайта) — независимый русскоязычный проект, не связанный с одноимёнными приложениями в Google Play.
