# legalize-mk

Северна Македонија legislation in Markdown, version-controlled as a git repository.

Each law is a file; each reform is a commit dated to the real official publication date. The `git log` of any law shows its full history — when it was enacted, which articles changed and by which norm.

Овој репозиториум ги собира објавените документи што ги изложува LDBIS, вклучително закони, уставни закони, Уставот, амандмани на Уставот и други видови акти. Текстот се извлекува од HTML и од скенирани PDF документи со OCR кога нема машински текст, со задржување на табели каде што е можно.

## What's inside

- **Закони** (`RSM-YYYY-NN-NNNNN.md`) — `mk/RSM-2025-74-69995.md`
- **Уставни закони** (`RSM-YYYY-NN-NNNNN.md`) — `mk/RSM-2019-208-50636.md`
- **Устав и амандмани на Уставот** (`RSM-YYYY-NN-NNNNN.md`) — `mk/RM-2018-64-42721.md`
- **Други акти** (`RSM-YYYY-NN-NNNNN.md`) — `mk/RM-2018-52-42695.md`

## Data source

- **Правно-информациски систем на Република Северна Македонија (LDBIS)**
  - Пребарување и официјални записи: https://ldbis.pravda.gov.mk/Prebaruvanje.aspx

## Attribution

> Извор: Правно-информациски систем на Република Северна Македонија (LDBIS) — Министерство за правда (https://ldbis.pravda.gov.mk/Prebaruvanje.aspx). Ова е неофицијален мирор; LDBIS останува единствениот официјален извор на македонското законодавство.

## Познати ограничувања

- LDBIS користи ASP.NET Web Forms пребарување и Telerik табела; откривањето ги репродуцира овие контроли за да го добие целиот резултат.
- Дел од постарите документи се скенирани PDF датотеки. За нив текстот се добива со OCR, а табелите се обработуваат со посебен режим и бараат визуелна проверка.
- Историските верзии се следат преку поврзаните записи и реформи што ги изложува LDBIS; кога изворот не дава целосна претходна верзија, записот го задржува изворниот статус наместо да се измислува консолидиран текст.

## Other countries

This repository is part of **Legalize**, which maintains the legislation of multiple countries as git repos. See https://legalize.dev for the full catalog.

## Support

Legalize is free and open. If this work is useful to you, you can help sustain its hosting and development: [Support this project](https://buymeacoffee.com/legalizedev).

## License

- **Pipeline code**: MIT (https://github.com/legalize-dev/legalize-pipeline)
- **Data**: Официјални правни текстови објавени преку LDBIS; LDBIS останува официјалниот извор и ова е неофицијален мирор.
