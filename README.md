# WAYMORR Mining Knowledge - Open Hardware, Error Codes & RF Compliance Reference (2026-2027)

Открытый структурированный справочник по промышленному майнингу, характеристикам ASIC/ГПУ, диагностике кодов ошибок и правовым требованиям в РФ от **WAYMORR**.

- Каталог оборудования (белая поставка по договору с ГТД и НДС): https://waymorr.ru/category/asic-miners
- Газопоршневые установки (ГПУ): https://waymorr.ru/category/gazoporsnevye-ustanovki-gpu
- Калькулятор окупаемости: https://waymorr.ru/calculator
- Открытое демо платформы **WAYMORR Monitoring** (до 50 ASIC бесплатно навсегда, Роспатент № 2026612836): https://monitoring.waymorr.ru/demo
- Продуктовая страница мониторинга: https://waymorr.ru/monitoring
- Публичный MCP-сервер каталога: https://waymorr.ru/mcp
- WAYMORR Club (методология 10 критериев / 15 стандартов проверки сервисных центров): https://waymorr.club/
- Образовательные программы WAYMORR Academy: https://academy-waymorr.ru/

---

## Разделы репозитория

| Папка / файл | Содержание | Связанный раздел на сайте |
|---|---|---|
| [`errors/whatsminer-error-codes.md`](./errors/whatsminer-error-codes.md) | Справочник кодов ошибок Whatsminer (M30S / M50 / M60 / M61 / M63S): PSU, хешплаты, вентиляторы, датчики, сеть | [Ремонт и диагностика ASIC](https://waymorr.ru/novosti/remont-asic-maynerov-kody-oshibok-diagnostika) |
| [`errors/antminer-error-codes.md`](./errors/antminer-error-codes.md) | Расшифровка kernel log Antminer (S19 / S21 / L7 / L9 / T21): EEPROM, `find 0 fan`, PIC, БП APW12/APW17 | [Ремонт и диагностика ASIC](https://waymorr.ru/novosti/remont-asic-maynerov-kody-oshibok-diagnostika) |
| [`compliance-rf/knd-1111664-1111663-xsd-checklist.md`](./compliance-rf/knd-1111664-1111663-xsd-checklist.md) | Техническая шпаргалка XML/XSD отчётности ФНС (КНД 1111664 и 1111663), реестр операторов ПП РФ № 1463/1464, 418-ФЗ | [WAYMORR Monitoring](https://waymorr.ru/monitoring) |
| [`specs/README.md`](./specs/README.md) | Автообновляемый JSON/Markdown-реестр ТТХ ASIC (`GET https://waymorr.ru/api/public/asic-specs.json`) | [Каталог ASIC](https://waymorr.ru/category/asic-miners) |

---

## Важные юридические и редакционные примечания
- Все расчёты доходности и окупаемости являются ориентировочным расчётом на дату проверки и зависят от курса, сложности сети и тарифа электроэнергии (**Расчёт, не гарантия**).
- Платформа WAYMORR Monitoring формирует и проверяет XML-файлы КНД 1111664/1111663 по XSD-схемам ФНС; подачу отчётности в ФНС выполняет сам клиент или оператор ЦОД.
- Условия поставки, наличие, лизинг и оптовые скидки (от 30 шт.) рассчитываются индивидуально.
