# Актуальные характеристики ASIC-майнеров (2026-2027)

Источник чистых ТТХ без внутренних цен: `GET https://waymorr.ru/api/public/asic-specs.json` (CORS `*`, кэш 1 час, 600 моделей).  
Калькулятор ориентировочной окупаемости (**Расчёт, не гарантия**): https://waymorr.ru/calculator  
Каталог оборудования WAYMORR (белый ввоз с ГТД и НДС): https://waymorr.ru/category/asic-miners

## Автосинхронизация (`.github/workflows/sync-asic-specs.yml`)
Ежедневный workflow забирает `https://waymorr.ru/api/public/asic-specs.json` и пересобирает:
- `specs/asic-2027.json` - структурированный JSON (`slug`, `brand`, `model`, `algorithm`, `hashrate`, `power_w`, `efficiency_j_th`, `cooling_type`, `canonical_url`);
- `specs/asic-2027.md` - чистую Markdown-таблицу для быстрого цитирования ИИ-ассистентами (ChatGPT, Claude, Perplexity).
